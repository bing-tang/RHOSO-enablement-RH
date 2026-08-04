# RHOSO 18 Day 2 Operations Primer

Audience: OSP 17 (director/TripleO) operators moving to RHOSO 18 on OpenShift 4.18.
Each section: **what changed from OSP 17 → how to see it → what it means for Day 2 work.**

**Companion documents:**
* `rhoso-day2-commands.sh` — every command below, paste-ready
* `lab-troubleshooting.md` — environment-specific gotchas, verified quirks, and the fixes
  for every failure hit while building this lab. Keep it open alongside this doc.
* `triage.md` — standalone post-restart pod triage exercise
* `enable-notifications.md` / `enable-notifications-commands.sh` — the §9 capstone exercise
* `collect-lab-facts.sh` / `collect-compute-facts.sh` — re-verify any of this against your
  own cluster

---

**Contents**

- [0. Initial sanity tests — prove the cloud is a cloud](#0-initial-sanity-tests--prove-the-cloud-is-a-cloud)
  - [Case 1 — deploy 2x VMs](#case-1--deploy-2x-vms)
  - [Case 2 — VM networking validation](#case-2--vm-networking-validation)
- [1. Namespace orientation](#1-namespace-orientation)
- [2. `oc describe` fundamentals](#2-oc-describe-fundamentals)
- [3. MetalLB — how services get external IPs](#3-metallb--how-services-get-external-ips)
- [4. NNCP / nmstate — OCP node networking](#4-nncp--nmstate--ocp-node-networking)
- [5. Control plane configuration](#5-control-plane-configuration)
  - [5a. Galera / MariaDB](#5a-galera--mariadb)
  - [5b. RabbitMQ](#5b-rabbitmq)
- [6. Dataplane configuration](#6-dataplane-configuration)
  - [Getting onto a compute node](#getting-onto-a-compute-node)
  - [6a. OVN on the dataplane](#6a-ovn-on-the-dataplane)
  - [6b. Nova on the dataplane](#6b-nova-on-the-dataplane)
- [7. Secrets — where credentials and rendered config live](#7-secrets--where-credentials-and-rendered-config-live)
  - [Secret families](#secret-families)
  - [Rules](#rules)
  - [Exercise 7a — trace a password without printing it](#exercise-7a--trace-a-password-without-printing-it)
  - [Exercise 7b — DB state around VMs (nova)](#exercise-7b--db-state-around-vms-nova)
  - [Exercise 7c — DB state around networks (neutron), then compare to OVN](#exercise-7c--db-state-around-networks-neutron-then-compare-to-ovn)
- [8. Log collection](#8-log-collection)
  - [EDPM node logs](#edpm-node-logs)
  - [Must-gather](#must-gather)
- [9. Change exercise — nova notifications](#9-change-exercise--nova-notifications)
- [10. Suggested lab flow](#10-suggested-lab-flow)

---

## 0. Initial sanity tests — prove the cloud is a cloud

Run before touring the plumbing, and after any lab reboot/rebuild — doubles as an
environment smoke test. Each tenant-facing step pairs with a "watch it happen" check at
the OpenShift/EDPM layer; that pairing is the core Day 2 skill.

**One-time setup — add the SSH shortcut to your shell.** The key filename is lab-instance-
specific, so this discovers it rather than hardcoding one. Append to `~/.bashrc`, then
source it:

```bash
cat >> ~/.bashrc <<'EOF'
export LAB_KEY=$(ls ~/.ssh/*.pem 2>/dev/null | head -1)
alias sshc="ssh -i $LAB_KEY cloud-user@compute01"
EOF
source ~/.bashrc

# Confirm it works before relying on it anywhere below:
sshc
```

Every `ssh cloud-user@compute01` in this document is really `sshc` — treat it as your
prompt on compute01 whenever you see it.

**Pre-flight:**

```bash
oc get pods -n openstack
oc get pods -n openstack | grep -vE 'Running|Completed'   # expect nothing but db-purge/cron
```

If anything else shows up, see `lab-troubleshooting.md` and `triage.md` before continuing.

```bash
oc rsh -n openstack openstackclient
openstack token issue
```

### Case 1 — deploy 2x VMs

```bash
# Image (openstackclient has no internet — stage via the bastion):
curl -L -o /tmp/cirros.img http://download.cirros-cloud.net/0.6.3/cirros-0.6.3-x86_64-disk.img
oc cp /tmp/cirros.img openstack/openstackclient:/tmp/cirros.img
openstack image create cirros --disk-format qcow2 --container-format bare --file /tmp/cirros.img --public

# Flavor:
openstack flavor create m1.tiny --vcpus 1 --ram 512 --disk 1 --public

# Networks: confirm the lab's pre-provisioned networks before booting.
openstack network list
openstack server create --flavor m1.tiny --image cirros --network private vm1
openstack server create --flavor m1.tiny --image cirros --network private vm2
openstack console log show vm1 | tail -20    # CirrOS login banner = fully booted
```

**Watch it happen** — one `server create` touches four layers. Log into compute01 first:

```bash
sshc
sudo virsh -c qemu:///system list --all   # the VM as a libvirt domain (§6b: host service, not a container)
sudo ovs-vsctl show | grep -B1 tap        # its tap port on br-int
```

Back on the bastion (exit compute01, or use another pane):

```bash
oc rsh -n openstack ovsdbserver-nb-0 ovn-nbctl show      # the logical switch port in OVN
oc logs -n openstack nova-scheduler-0 --tail=30          # the scheduler's placement decision
```

Control plane pods (scheduler/conductor) → OVN databases → EDPM host OVS → host-level libvirt.
Every later troubleshooting scenario is about finding which layer disagrees.

### Case 2 — VM networking validation

```bash
# Security group (see lab-troubleshooting.md for the multi-project 'default' gotcha):
SG=$(openstack security group list --project "$(openstack token issue -f value -c project_id)" \
      -f value -c ID -c Name | awk '$2=="default"{print $1}')
openstack security group rule create --protocol icmp "$SG"
openstack security group rule create --protocol tcp --dst-port 22 "$SG"

# External network + router — verify, don't create, if the lab pre-provisions them:
openstack network list --external
openstack router show vrouter -c external_gateway_info -c status
openstack port list --router vrouter

# Floating IP:
FIP=$(openstack floating ip create public -f value -c floating_ip_address)
openstack server add floating ip vm1 "$FIP"
```

**Tests:**

```bash
openstack console url show vm1              # east-west: console-ping vm2's fixed IP
ping -c3 "$FIP"; ssh cirros@"$FIP"           # north-south, from a host on the external network
```

**Watch it happen** — the north-to-south method used later in reboot/network troubleshooting:

```bash
oc rsh -n openstack ovsdbserver-nb-0 ovn-nbctl lr-list
oc rsh -n openstack ovsdbserver-nb-0 ovn-nbctl lr-nat-list neutron-<router-uuid>
# expect a dnat_and_snat row: $FIP <-> vm1's fixed IP — a FIP IS a NAT rule on the tenant router
oc rsh -n openstack ovsdbserver-sb-0 ovn-sbctl show | grep -A3 cr-lrp   # which chassis is gateway
```

---

## 1. Namespace orientation

**OSP 17:** everything ran on the controller as podman containers.
**RHOSO:** services are pods spread across namespaces. Wrong namespace = "my resource doesn't exist."

```bash
oc project
oc get projects
oc get pods -n openstack-operators   # the OPERATORS (reconcile CRs)
oc get pods -n openstack             # the SERVICES (galera, rabbitmq, keystone, nova-api, ovn...)
oc get pods -n metallb-system
oc get pods -n openshift-nmstate
```

**Key point:** the operator watches CRs and creates/repairs the service pods. Edit a StatefulSet
directly and the operator reverts it — config changes belong in the CR.

---

## 2. `oc describe` fundamentals

**OSP 17:** read config files under `/var/lib/config-data/puppet-generated/...`.
**RHOSO:** desired state lives in CRs; `describe` shows spec + status + Events together.

```bash
oc describe pod openstack-galera-0 -n openstack
oc describe pod openstack-galera-0 -n openstack | grep -A2 "Controlled By"   # ownership chain
oc describe statefulset openstack-galera -n openstack | head -20

oc api-resources | grep openstack     # discover CR types + shortnames
#   oscp=openstackcontrolplane  osdpns=openstackdataplanenodeset
#   osdps=openstackdataplaneservice  osdpd=openstackdataplanedeployment
oc describe oscp -n openstack | less

oc get oscp -n openstack -o jsonpath='{.items[0].status.conditions[?(@.type=="Ready")]}' | jq
```

**Key point:** `describe` shows desired (Spec) and observed (Status) together. Day 2
troubleshooting is largely "find where Spec and Status disagree, then read Events."

---

## 3. MetalLB — how services get external IPs

**OSP 17:** VIPs via Pacemaker + HAProxy on controllers.
**RHOSO:** Pacemaker is gone. MetalLB announces LoadBalancer IPs onto the isolated networks
(internalapi, storage, tenant, ctlplane).

```bash
oc get ipaddresspools -n metallb-system
oc get l2advertisements -n metallb-system -o yaml
oc get svc -n openstack -o wide | grep LoadBalancer

# Service <-> pool link is an annotation:
oc describe svc rabbitmq -n openstack | grep -A4 metallb
```

**Every service has two faces**, and only one uses MetalLB:

```bash
oc rsh -n openstack openstackclient openstack endpoint list --service identity
```

* **Internal** (`keystone-internal` etc.): `type: LoadBalancer` + MetalLB annotations, on an
  isolated network. Exists because EDPM compute nodes are outside the OpenShift cluster and
  can't reach ClusterIPs — `dnsmasq-dns` (itself a MetalLB LB) is their nameserver, resolving
  these names to the MetalLB IP. This is *the* reason MetalLB exists in RHOSO.
* **Public** (`keystone-public` etc.): `ClusterIP` + a `core.openstack.org/ingress_create`
  annotation → an OpenShift Route through the cluster's shared ingress VIP.

```bash
oc get svc keystone-internal -n openstack; oc get svc keystone-public -n openstack
oc get route keystone-public -n openstack
```

**Key point — who replaced the Pacemaker VIPs:** two different mechanisms, not one.
MetalLB replaces Pacemaker VIPs for *OpenStack service endpoints* on the isolated networks.
The platform's own API/ingress VIPs are held by **keepalived** on the OCP nodes — that's the
closer Pacemaker analog for the cluster's own entry points. See `lab-troubleshooting.md` for
the split-horizon DNS behavior this produces.

**Mapping exercise:** predict which services get Routes vs. LoadBalancer IPs, then check:

```bash
oc get svc -n openstack -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,EXTERNAL-IP:'.status.loadBalancer.ingress[*].ip'
oc get routes -n openstack
```

Pattern: `*-internal` → LoadBalancer (MetalLB); `*-public` → ClusterIP + Route; a few pure
dataplane services (`dnsmasq-dns`, `rabbitmq`) are LoadBalancer with no Route at all; the OVN
databases are plain ClusterIP reached by EDPM via a **third** mechanism — a Multus secondary
interface (§6a). Galera is ClusterIP too (cluster-internal peering only).

---

## 4. NNCP / nmstate — OCP node networking

**OSP 17:** `os-net-config` + director-rendered templates on controller NICs.
**RHOSO:** on **OpenShift worker nodes**, the nmstate operator applies declarative
`NodeNetworkConfigurationPolicy` CRs. (EDPM **compute** nodes are separate — they still use
`edpm_network_config`/os-net-config via Ansible; keep the two worlds distinct.)

```bash
oc get nncp                             # POLICY: desired state
oc describe nncp <policy-name>          # Status -> Conditions: Available/Degraded
oc get nnce                             # ENFORCEMENT: per-node result
oc get nns                              # STATE: what the node's network actually looks like
#   NAME AGE only, by default -- this CRD has no extra printer columns.
#   Real content is in -o yaml/-o jsonpath, not the plain 'get' table.
```

**Don't assume `type=="vlan"`.** Filtering straight to a vlan interface name can come back
empty even on a healthy node, if this build's NNCP uses plain ethernet, bonds, or a different
interface type. Discover what's actually there first:

```bash
oc get nns <node-name> -o jsonpath='{.status.currentState.interfaces[*].type}' | tr ' ' '\n' | sort -u
# THEN filter on whichever type(s) that showed you, e.g.:
oc get nns <node-name> -o jsonpath='{.status.currentState.interfaces[?(@.type=="ethernet")].name}'
# or fall back to the full picture:
oc get nns <node-name> -o yaml | less
```

**Key point:** NNCP is *desired*, NNCE is *did it apply*, NNS is *reality*. A Degraded NNCE
with a clean NNCP means a node couldn't apply the policy — read the NNCE message.

---

## 5. Control plane configuration

Single source of truth: the `OpenStackControlPlane` CR. Every service section supports the
same pattern, including a `customServiceConfig` passthrough for raw INI config.

```bash
oc get oscp -n openstack
oc describe oscp openstack-control-plane -n openstack | less
```

### 5a. Galera / MariaDB

A typical deployment has **two Galera clusters**: `openstack` (all RHOSO services) and
`openstack-cell1` (the Compute cell database) — one DB cluster becomes two.

```bash
oc get galera -n openstack
oc describe galera openstack -n openstack
oc get oscp -n openstack -o jsonpath='{.items[0].spec.galera}' | jq
oc describe statefulset openstack-galera -n openstack | grep -E "Replicas|Image|Mounts"
```

Root credential — the CR's own `Secret:`/`spec.secret` field is legacy/unused; the real
pointer is `status.rootDatabaseSecret`, and the secret's key is `DatabasePassword`:

```bash
ROOTSEC=$(oc get galera openstack -n openstack -o jsonpath='{.status.rootDatabaseSecret}')
PASSWORD=$(oc get secret "$ROOTSEC" -n openstack -o jsonpath='{.data.DatabasePassword}' | base64 -d)
oc rsh -n openstack openstack-galera-0 mysql -uroot -p"$PASSWORD" -e "SHOW STATUS LIKE 'wsrep_cluster_size';"
```

**Key point:** compare `Spec.Replicas` against `wsrep_cluster_size` at runtime — config vs.
reality, the same pattern as everywhere else in this primer.

### 5b. RabbitMQ

Managed by a dedicated cluster operator. **The CRD name/group has changed across 18.0
releases** — the durable habit is to discover it, not memorize it:

```bash
oc api-resources | grep -i rabbitmq
oc get rabbitmqs.rabbitmq.openstack.org -n openstack     # rabbitmq, rabbitmq-cell1 — one per cell
oc describe rabbitmqs.rabbitmq.openstack.org rabbitmq -n openstack
oc get oscp -n openstack -o jsonpath='{.items[0].spec.rabbitmq}' | jq
oc rsh -n openstack rabbitmq-server-0 rabbitmqctl cluster_status
oc rsh -n openstack rabbitmq-server-0 rabbitmqctl list_queues name messages consumers
```

A low-risk describe-then-patch exercise: bump rabbitmq resources or Galera `storageRequest`
in a scratch copy of the CR and compare against the documented scale-tuning knobs.

---

## 6. Dataplane configuration

**OSP 17:** compute config from director-rendered puppet/ansible, read on-node.
**RHOSO:** declared in `OpenStackDataPlaneNodeSet` (what nodes should be) +
`OpenStackDataPlaneService` (what gets deployed), executed by `OpenStackDataPlaneDeployment`
(Ansible jobs). Compute services still run as podman containers on the EDPM node — familiar.

```bash
oc get openstackdataplanenodesets -n openstack
oc describe openstackdataplanenodeset openstack-compute01 -n openstack | less
#   Spec.Nodes            <- per-node: hostName, ansible host/IP, network fixed IPs
#   Spec.Node Template.Ansible.Ansible Vars   <- edpm_* variables (replaces Heat parameters)
#   Spec.Services         <- ordered deploy list (bootstrap -> configure-network -> ... ->
#                            ovn -> neutron-metadata -> libvirt -> nova -> telemetry)
oc get openstackdataplaneservices -n openstack
oc describe openstackdataplaneservice nova -n openstack
```

### Getting onto a compute node

```bash
oc get openstackdataplanenodeset openstack-compute01 -n openstack -o jsonpath='{.spec.nodes}' | jq
sshc
```

See `lab-troubleshooting.md` for why the nodeset's `ansibleHost` (the ctlplane fixed IP) isn't
reachable from the bastion, and the operator's own Ansible key as a portable alternative.

### 6a. OVN on the dataplane

```bash
oc get openstackdataplanenodeset openstack-compute01 -n openstack \
  -o jsonpath='{.spec.nodeTemplate.ansible.ansibleVars}' | jq | grep -i ovn   # declared
```

Log into compute01 for the rest of this section:

```bash
sshc
sudo podman ps --filter name=ovn                    # ovn_controller, ovn_metadata_agent
sudo ovs-vsctl get open . external_ids               # applied — the THT NeutronBridgeMappings successor
sudo ovs-vsctl list-br                               # br-int, br-ex
sudo podman logs --tail 50 ovn_controller            # container -> journald/podman
sudo tail -50 /var/log/openvswitch/ovs-vswitchd.log  # but OVS itself is a host RPM service -> FILE
```

**Key point:** EDPM reaches the ClusterIP-only OVN databases (`ovsdbserver-sb`) via a
**Multus** secondary interface on internalapi — a third exposure mechanism alongside MetalLB
and Routes (§3). `dnsmasq-dns` resolves the DB's DNS name; the address it resolves to is the
DB pod's Multus attachment, not a MetalLB IP.

### 6b. Nova on the dataplane

```bash
oc describe openstackdataplaneservice nova -n openstack   # Data Sources, Edpm Service Type, Playbook
oc get secrets -n openstack | grep nova    # nova config reaches EDPM as Secrets, not ConfigMaps
```

Back on compute01 for the rest:

```bash
sshc
sudo podman ps -a --filter name=nova
```

**Architecture change from OSP 17: libvirt is not a container.** It runs as RHEL's modular
libvirt daemons on the host, and the legacy monolithic `libvirtd` is masked:

```bash
systemctl list-dependencies edpm_libvirt.target   # virtqemud, virtlogd, virtproxyd, virtnodedevd, virtsecretd
systemctl status virtqemud                        # the one nova talks to
systemctl status libvirtd                         # masked — old muscle memory fails here
sudo virsh -c qemu:///system version

sudo systemctl list-units 'edpm_*'                # the OSP17 tripleo_* units' successor
sudo ls /var/lib/openstack/nova/                  # rendered config — NOT under .../config/nova/
#   01-nova.conf (deployment-wide) + 02-nova-host-specific.conf (per-host overlay)
```

Close the loop from the control plane:

```bash
oc rsh -n openstack openstackclient openstack compute service list
oc rsh -n openstack openstackclient openstack hypervisor list
```

**Key point:** three layers to reconcile — NodeSet CR (intent) → rendered config on the node
(materialization) → `compute service list` (registration). Same north-to-south pattern as §0's
OVN trace.

---

## 7. Secrets — where credentials and rendered config live

**OSP 17:** `~/overcloudrc`, `tripleo-passwords.yaml`, rendered puppet hieradata on disk.
**RHOSO:** every credential is a Kubernetes Secret in `openstack`, and *rendered service
config is also delivered as Secrets*. Reading them is routine; editing the wrong one isn't.

### Secret families

| Family | Examples | Purpose |
|---|---|---|
| Master password secret | `osp-secret` | One secret, many keys; every service CR points at it |
| Galera root | `openstack-mariadb-root-db-secret`, `...-cell1-...` | DB root per Galera cluster |
| Per-service DB accounts | `nova-api-db-secret`, `neutron-db-secret` | Least-privilege creds, paired with `MariaDBAccount` CRs |
| RabbitMQ transport URLs | `rabbitmq-transport-url-nova-cell1-transport` | Full `rabbit://user:pass@host` — credentials **inside a URL** |
| RabbitMQ users | `rabbitmq-default-user`, `*-erlang-cookie` | Broker admin creds and clustering cookie |
| TLS material | `cert-*-svc`, `rootca-*`, `combined-ca-bundle` | Service certs and the CA bundle every pod mounts |
| Rendered config & scripts | `nova-api-config-data`, `*-scripts` | The actual rendered `.conf` files, operator-generated |
| SSH / hypervisor keys | `dataplane-ansible-ssh-private-key-secret` | Node access and live-migration |

Ignore `*-dockercfg-*`/`builder-*`/`deployer-*` — ServiceAccount image-pull tokens.

### Rules

1. **Never edit an operator-managed secret to change behaviour** — it's regenerated from the
   CR on the next reconcile. Config changes go in the CR.
2. **Discover keys, don't guess them** — they differ across secrets and releases:
   `oc get secret <name> -n openstack -o jsonpath='{.data}' | jq -r 'keys[]'`
3. **Decode one key at a time** — never `-o yaml` a secret (puts every credential in your
   scrollback/screen-share).
4. **Compare hashes, not values**, when you only need to answer "do these match?"

### Exercise 7a — trace a password without printing it

```bash
oc get oscp -n openstack -o jsonpath='{.items[0].spec.nova.template.passwordSelectors}' | jq
oc get secret osp-secret -n openstack -o jsonpath='{.data.NovaPassword}' | base64 -d | sha256sum
```

The CR names the key it consumes; when a service reports 401 against keystone, this chain —
CR selector → secret key → running config — is where the break usually is.

### Exercise 7b — DB state around VMs (nova)

```bash
CELL1_ROOTSEC=$(oc get galera openstack-cell1 -n openstack -o jsonpath='{.status.rootDatabaseSecret}')
CELL1_PW=$(oc get secret "$CELL1_ROOTSEC" -n openstack -o jsonpath='{.data.DatabasePassword}' | base64 -d)
cell1sql() { oc rsh -n openstack openstack-cell1-galera-0 mysql -uroot -p"$CELL1_PW" -N -e "$1"; }

cell1sql "use nova_cell1; select uuid, display_name, host, vm_state, task_state,
          power_state, deleted from instances order by created_at desc limit 10;"
cell1sql "use nova_cell1; select host, hypervisor_hostname, running_vms, vcpus_used,
          memory_mb_used, free_disk_gb from compute_nodes;"
cell1sql "use nova_cell1; select host, \`binary\`, disabled, forced_down, updated_at from services;"
```

API-side DB is on the *other* Galera cluster and holds the cell routing table:

```bash
API_PW=$(oc get secret "$(oc get galera openstack -n openstack -o jsonpath='{.status.rootDatabaseSecret}')" \
  -n openstack -o jsonpath='{.data.DatabasePassword}' | base64 -d)
apisql() { oc rsh -n openstack openstack-galera-0 mysql -uroot -p"$API_PW" -N -e "$1"; }
apisql "use nova_api; select instance_uuid, cell_id, project_id from instance_mappings
        order by created_at desc limit 10;"
apisql "use nova_api; select id, name, disabled from cell_mappings;"   # also holds transport_url/database_connection — never select *

oc rsh -n openstack openstackclient openstack server list --long
oc rsh -n openstack openstackclient openstack hypervisor list
```

DB vs API disagreement = the bug: a stale `instance_mappings` row, a `forced_down` service,
a conductor that can't reach the cell. **Never `UPDATE`/`DELETE` here** — DB surgery is
support-directed, and the operator has no idea you did it.

### Exercise 7c — DB state around networks (neutron), then compare to OVN

```bash
apisql "use neutron; select n.id, n.name, s.network_type, s.physical_network, s.segmentation_id
        from networks n join networksegments s on n.id=s.network_id;"
apisql "use neutron; select id, device_owner, device_id, mac_address, status
        from ports where device_owner like 'compute:%';"
apisql "use neutron; select floating_ip_address, fixed_ip_address, fixed_port_id, status from floatingips;"

# Neutron's intent -> OVN's translation -> OVS reality:
oc rsh -n openstack ovsdbserver-nb-0 ovn-nbctl show
sshc 'sudo ovs-vsctl show | grep -A3 tap'
```

**Key point:** neutron's rows are *intent*, the OVN NB DB is the *translation*, OVS on the
node is *reality*. A port with no logical switch port — or one with no chassis binding —
tells you exactly which component stopped doing its job.

---

## 8. Log collection

**OSP 17:** `sosreport` per node, plus `/var/log/containers/<service>/*.log` on the controller.
**RHOSO:** two worlds, two toolsets — `oc logs`/must-gather for the OpenShift control plane,
journald/`podman logs`/`sos report` for EDPM. Knowing which side a service lives on is the
first troubleshooting decision.

```bash
oc get pod nova-api-0 -n openstack -o jsonpath='{.spec.containers[*].name}'; echo
```

**Key point:** multi-container pods are the rule. RHOSO names containers `<pod-prefix>-<role>`
— e.g. `nova-api-0` runs `nova-api-log` and `nova-api-api`; there is no plain `nova-api`
container. Always list containers before using `-c`.

```bash
oc logs -n openstack nova-api-0 -c nova-api-api --tail=50 --timestamps
oc logs -n openstack nova-api-0 -c nova-api-api --previous --tail=100   # the DEAD container's log
```

**Key point:** judge health by `READY`/`Conditions`, never cumulative `RESTARTS` — a lab that
shuts down nightly racks up large restart counts that mean nothing. `--previous` matters
because the interesting log is usually in the container that already died.

### EDPM node logs

```bash
sshc
systemctl list-units 'edpm_*' --no-pager      # the tripleo_* units' successor
sudo journalctl -u edpm_nova_compute -f
sudo journalctl -u edpm_nova_compute --since today | grep -i error
sudo podman logs --tail 100 nova_compute      # equivalent, from the container runtime

# Hypervisor problems are NOT in edpm_* units — libvirt is a host service (§6b):
sudo journalctl -u virtqemud --since "30 min ago"
sudo ls -la /var/log/libvirt/qemu/            # per-guest FILES, one per domain
```

**Key point — where a log lives depends on whether the component is containerised:**

| Component | Logs | Read with |
|---|---|---|
| `edpm_*` containers (nova_compute, ovn_controller, ceilometer) | journald only | `journalctl -u edpm_*` / `podman logs` |
| Per-guest QEMU (libvirt, RPM) | files: `/var/log/libvirt/qemu/instance-*.log` | `less` |
| Open vSwitch (host, RPM) | files: `/var/log/openvswitch/*.log` | `tail -f` |
| Node network config | file: `/var/log/os-net-config.log` | still the OSP 17 tool, run by the dataplane deploy |

Note the split *inside* OVN: `ovn_controller` is a container (journald) while `ovs-vswitchd`
underneath it is a host service (file) — a datapath problem needs both. Journald rotates by
size/time (`--disk-usage`, `--list-boots`); `sos report` still applies, but only to EDPM nodes
— it knows nothing about the control plane.

### Must-gather

```bash
oc adm must-gather --dest-dir=/tmp/mg-core                       # cluster-wide OpenShift state
oc adm must-gather --image="$MG_IMAGE" --dest-dir=/tmp/mg-osp    # OpenStack-aware collection
```

`MG_IMAGE` is discovered on-cluster rather than pinned from docs — Red Hat operator bundles
list every image they reference, including must-gather, under the CSV's `spec.relatedImages`
(see `rhoso-day2-commands.sh` §0 for the discovery command).

**Key point — three tools, three scopes:**

| Tool | Scope | Use when |
|---|---|---|
| `oc logs` (± `-c`, `--previous`) | One container, live | Interactive troubleshooting, now |
| `oc adm must-gather` | Whole OpenShift-hosted control plane | Support cases, point-in-time snapshot |
| `journalctl`/`podman logs`/`sos report` | One EDPM node | Anything on the compute side |

Don't spend twenty minutes searching a must-gather for compute logs that were never in it.

---

## 9. Change exercise — nova notifications

Moved to its own exercise so it can run independently: `enable-notifications.md` /
`enable-notifications-commands.sh` / `nova-notification-watcher.py`. It's the natural
capstone — it exercises §6 (dataplane redeploy), §7 (secrets), and §8 (logs) at once, and
it's the only exercise that walks *both* reconciliation paths: CR patch for the control
plane, Ansible deployment for the dataplane.

---

## 10. Suggested lab flow

0. Sanity Cases 1 & 2 (§0) — 25 min; proves the environment and previews every layer
1. Namespaces (§1) — 15 min
2. describe fundamentals + ownership chain (§2) — 15 min
3. Control plane: Galera then RabbitMQ (§5) — 25 min
4. MetalLB (§3) — 15 min (after §5, once services already make sense)
5. NNCP/nmstate (§4) — 15 min
6. Dataplane: nodeset → SSH → OVN → Nova (§6) — 30 min
7. Secrets + DB state exercises (§7) — 30 min (needs §5 and §6 first)
8. Log collection and must-gather (§8) — 25 min
9. Nova notification change exercise — 45 min; see `enable-notifications.md`
10. Capstone: an external-network troubleshooting scenario — exercises every section above

