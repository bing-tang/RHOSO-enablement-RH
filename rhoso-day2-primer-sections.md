# RHOSO 18 Day 2 Operations Primer — Lab Sections

Audience: OSP 17 (director/TripleO) operators moving to RHOSO 18 on OpenShift 4.18.
Each section: **concept bridge from OSP 17 → hands-on steps → what to look for**.

> ✅ All commands, resource names, and expected outputs in this document were verified
> against the live lab (cluster-wk2v2, RHOSO 18.0.21 on OCP 4.18 baremetal, July 2026).
> Resource names such as CRD groups drift across 18.0.z releases — re-verify after a
> lab rebuild using the companion `collect-lab-facts.sh` / `collect-compute-facts.sh`.

---

**Contents**

- [0. Initial sanity tests — prove the cloud is a cloud](#0-initial-sanity-tests--prove-the-cloud-is-a-cloud)
  - [Case 1 — OpenStack validation: deploying 2x VMs](#case-1--openstack-validation-deploying-2x-vms)
  - [Case 2 — VM networking validation: networking sanity testing](#case-2--vm-networking-validation-networking-sanity-testing)
- [1. Namespace orientation ("where did everything go?")](#1-namespace-orientation-where-did-everything-go)
  - [Steps: navigating projects](#steps-navigating-projects)
  - [Key teaching point: operators own the pods](#key-teaching-point-operators-own-the-pods)
- [2. `oc describe` fundamentals](#2-oc-describe-fundamentals)
  - [Steps: reading a describe](#steps-reading-a-describe)
  - [Key teaching point: spec vs status](#key-teaching-point-spec-vs-status)
- [3. MetalLB — how services get external IPs now](#3-metallb--how-services-get-external-ips-now)
  - [Steps: MetalLB inventory](#steps-metallb-inventory)
  - [Exercise — trace both exposure paths for Keystone](#exercise--trace-both-exposure-paths-for-keystone)
  - [Mapping exercise — predict the pattern, then verify](#mapping-exercise--predict-the-pattern-then-verify)
  - [Key teaching point: who replaced the Pacemaker VIPs](#key-teaching-point-who-replaced-the-pacemaker-vips)
- [4. NNCP / nmstate — node networking without os-net-config (on OCP nodes)](#4-nncp--nmstate--node-networking-without-os-net-config-on-ocp-nodes)
  - [Steps — the three CR types](#steps--the-three-cr-types)
  - [Exercise: NNCP-vs-reality drift check](#exercise-nncp-vs-reality-drift-check)
  - [Key teaching point: desired, applied, reality](#key-teaching-point-desired-applied-reality)
- [5. Control plane configuration via describe](#5-control-plane-configuration-via-describe)
  - [5a. Galera / MariaDB](#5a-galera--mariadb)
  - [5b. RabbitMQ](#5b-rabbitmq)
- [6. Dataplane configuration via describe](#6-dataplane-configuration-via-describe)
  - [Getting onto a compute node](#getting-onto-a-compute-node)
  - [6a. OVN on the dataplane](#6a-ovn-on-the-dataplane)
  - [6b. Nova on the dataplane](#6b-nova-on-the-dataplane)
- [7. Secrets — where credentials and rendered config actually live](#7-secrets--where-credentials-and-rendered-config-actually-live)
  - [The eight kinds of secret in this namespace](#the-eight-kinds-of-secret-in-this-namespace)
  - [Four rules for handling secrets on a live cloud](#four-rules-for-handling-secrets-on-a-live-cloud)
  - [Exercise 7a — trace one password from CR to running service (without printing it)](#exercise-7a--trace-one-password-from-cr-to-running-service-without-printing-it)
  - [Exercise 7b — print DB state around VMs (nova)](#exercise-7b--print-db-state-around-vms-nova)
  - [Exercise 7c — print DB state around networks (neutron), then compare to OVN](#exercise-7c--print-db-state-around-networks-neutron-then-compare-to-ovn)
- [8. Log collection during troubleshooting](#8-log-collection-during-troubleshooting)
  - [Steps: control plane logs with `oc logs`](#steps-control-plane-logs-with-oc-logs)
  - [Exercise 8a — read the restart counts, then explain them](#exercise-8a--read-the-restart-counts-then-explain-them)
  - [Exercise 8b — one VM boot, followed across five components](#exercise-8b--one-vm-boot-followed-across-five-components)
  - [Steps: EDPM node logs (the other world)](#steps-edpm-node-logs-the-other-world)
  - [Exercise 8c — must-gather, then find what you already read inside it](#exercise-8c--must-gather-then-find-what-you-already-read-inside-it)
  - [Key teaching point: three collection tools, three scopes](#key-teaching-point-three-collection-tools-three-scopes)
- [9. Change exercise — nova notifications, watched live](#9-change-exercise--nova-notifications-watched-live)
  - [Step 0 — the tmux cockpit](#step-0--the-tmux-cockpit)
  - [Step 1 — control plane: patch the CR](#step-1--control-plane-patch-the-cr)
  - [Step 2 — confirm the setting inside the nova-api pod](#step-2--confirm-the-setting-inside-the-nova-api-pod)
  - [Step 3 — dataplane: the half that produces the events](#step-3--dataplane-the-half-that-produces-the-events)
  - [Step 4 — retrieve connection details and verify RabbitMQ](#step-4--retrieve-connection-details-and-verify-rabbitmq)
  - [Step 5 — consume the events with the kombu watcher](#step-5--consume-the-events-with-the-kombu-watcher)
  - [Step 6 — roll it back, and prove the rollback](#step-6--roll-it-back-and-prove-the-rollback)
  - [Extension ideas for the same cockpit](#extension-ideas-for-the-same-cockpit)
- [10. Suggested lab flow / ordering](#10-suggested-lab-flow--ordering)
---

## 0. Initial sanity tests — prove the cloud is a cloud

Run these before touring the plumbing, and re-run them after any lab reboot or rebuild —
they double as the environment smoke test. Each tenant-facing step is paired with a
"watch it happen" check at the OpenShift or EDPM layer; that pairing is the Day 2 skill
this course teaches. All `openstack` CLI work happens inside the client pod:

```bash
oc rsh -n openstack openstackclient
openstack token issue        # auth sanity — admin credentials are preconfigured
```

### Case 1 — OpenStack validation: deploying 2x VMs

**Step 1 — get the CirrOS image in.** The openstackclient pod has no internet access;
download on the bastion and copy it in:

```bash
# On the bastion (check download.cirros-cloud.net for the newest release):
curl -L -o /tmp/cirros.img \
  http://download.cirros-cloud.net/0.6.3/cirros-0.6.3-x86_64-disk.img
oc cp /tmp/cirros.img openstack/openstackclient:/tmp/cirros.img

# Inside openstackclient:
openstack image create cirros --disk-format qcow2 --container-format bare \
  --file /tmp/cirros.img --public
openstack image list
```

*Watch it happen:* the image lands in Glance, whose backend is the cluster's Ceph
(`ocs-external-storagecluster-ceph-rbd` — the same storage class §5a showed backing Galera).

**Step 2 — a tiny flavor:**

```bash
openstack flavor create m1.tiny --vcpus 1 --ram 512 --disk 1 --public
```

**Step 3 — confirm the lab networks, then boot two instances on them:**

This lab pre-provisions the tenant and external networks — confirm both exist
before booting. Naming gotcha worth pointing out to students: the NETWORKS are
named `private` and `public`; `private-net` and `public-net` are their SUBNETS.
`server create` takes the network name.

```bash
openstack network list
# expect: private (geneve, Internal) and public (flat, External)
openstack network show private
openstack subnet show private-net     # 10.0.0.0/24
openstack subnet show public-net      # 192.168.0.0/16
# If either is missing (freshly rebuilt lab), stop and re-run the lab's network
# provisioning before continuing.

openstack server create --flavor m1.tiny --image cirros --network private vm1
openstack server create --flavor m1.tiny --image cirros --network private vm2

openstack server list --long     # both ACTIVE; Host column = compute01.lab...
# Expect one extra row: 'conversion-host' (SHUTOFF) — a leftover from the lab's
# migration content. It also appears in 'virsh list --all' on the compute.
openstack console log show vm1 | tail -20    # CirrOS login banner = fully booted
```

**Step 4 — watch it happen (the primer part).** From the bastion / compute01:

```bash
# The VM is a libvirt domain — and libvirt is a HOST systemd service, not a
# container (§6b). This surprises every OSP 17 admin:
ssh -i /home/lab-user/.ssh/wk2v2key.pem cloud-user@compute01
sudo virsh -c qemu:///system list

# Each VM grew a tap port on br-int:
sudo ovs-vsctl show | grep -B1 tap

# The same ports exist as logical switch ports in the OVN northbound DB:
oc rsh -n openstack ovsdbserver-nb-0 ovn-nbctl show

# And nova-scheduler in the openstack namespace made the placement decision
# (pod name verified):
oc logs -n openstack nova-scheduler-0 --tail=30
```

Teaching point: one `openstack server create` touched four layers — the control plane
pods (scheduler/conductor), the OVN databases, the EDPM host's OVS, and host-level
libvirt. Every later troubleshooting scenario is about finding which layer disagrees.

### Case 2 — VM networking validation: networking sanity testing

**Step 1 — security group rules** (VMs booted with the admin project's `default` group):

```bash
# Verified gotcha in this lab: TWO 'default' groups exist (one per project), so
# using the name errors with "Multiple security_group matches". Resolve your own
# project's group by ID first — a pattern worth teaching:
SG=$(openstack security group list \
      --project "$(openstack token issue -f value -c project_id)" \
      -f value -c ID -c Name | awk '$2=="default"{print $1}')
openstack security group rule create --protocol icmp "$SG"
openstack security group rule create --protocol tcp --dst-port 22 "$SG"
```

**Step 2 — external network.** Check whether the lab already provides one before creating:

```bash
openstack network list --external
# Verified: this lab pre-provisions it. Expect:
#   public  | flat | External   (physnet 'datacentre' -> br-ex via the §6a mapping)
# with subnet public-net = 192.168.0.0/16.
openstack subnet show public-net

# The environment also ships a complete worked example to inspect BEFORE building
# your own: router 'vrouter', and FIP 192.168.17.250 -> conversion-host (10.0.0.211).
openstack router show vrouter
openstack floating ip list
```

(If a rebuilt lab ever lacks the network: create it flat on physnet `datacentre` —
the §6a bridge mapping is what makes that name valid — and match the deploy's
subnet parameters.)

**Step 3 — verify the existing router's wiring, then attach a floating IP:**

Because the VMs sit on the pre-provisioned `private` network, the existing
`vrouter` already does the routing — the conversion-host FIP from step 2 is
living proof its gateway works. Verify rather than create:

```bash
openstack router show vrouter -c external_gateway_info -c status
# external_gateway_info must reference the 'public' network; Status ACTIVE
openstack port list --router vrouter
# expect an interface port on private-net (10.0.0.1) + the external gateway port

FIP=$(openstack floating ip create public -f value -c floating_ip_address)
openstack server add floating ip vm1 "$FIP"
echo "$FIP"
```

**Optional — a floating IP for vm2 as well.** Two variants worth showing:
pool-allocated (what tenants normally do) and requesting a specific address
(useful for labs and DNS-pinned services):

```bash
# Variant A — let Neutron pick from the pool:
FIP2=$(openstack floating ip create public -f value -c floating_ip_address)

# Variant B — request a specific free address from public-net instead:
#   FIP2=192.168.17.60
#   openstack floating ip create public --floating-ip-address "$FIP2"
# ("Unable to complete operation" = the address is outside the allocation
#  pool or already taken — openstack floating ip list shows what's in use)

openstack server add floating ip vm2 "$FIP2"
openstack floating ip list    # both VMs' rows plus the conversion-host entry
```

With both VMs holding FIPs, the bastion can reach each directly — and vm1 can
reach vm2 *via its FIP*, which hairpins through the router's NAT instead of
switching east-west. Comparing `ping <vm2-fixed-ip>` with `ping <vm2-fip>` from
vm1's console is a nice preview of how path choice changes what OVN does with
the packet.

**Step 4 — the tests:**

```bash
# East-west: log into vm1's console (creds cirros / gocubsgo) and ping vm2's
# fixed IP. The console URL is served through the verified
# nova-novncproxy-cell1-public Route (§3 Path B in action):
openstack console url show vm1

# North-south from outside — run on the BASTION, which sits directly on the
# external network (verified: eth1 = 192.168.17.243/16, same L2 as the FIPs):
ping -c3 "$FIP"
ssh cirros@"$FIP"      # password: gocubsgo
```

**Step 5 — watch it happen.** This is a live preview of scenario Q5's north-to-south method:

```bash
# The FIP is a dnat_and_snat rule on the logical router:
oc rsh -n openstack ovsdbserver-nb-0 ovn-nbctl lr-list
# expect ONE router: vrouter, shown as neutron-71ef694f-... (its Neutron UUID)
oc rsh -n openstack ovsdbserver-nb-0 ovn-nbctl lr-nat-list neutron-<vrouter-uuid>
# expect TWO dnat_and_snat rows on the SAME router (THREE if you did the
# optional vm2 floating IP):
#   192.168.17.250 <-> 10.0.0.211   (the pre-existing conversion-host FIP)
#   $FIP           <-> vm1's 10.0.0.x fixed IP   (yours — added seconds ago)
#   $FIP2          <-> vm2's 10.0.0.x fixed IP   (if the optional step was done)
# Watching your row appear next to the existing one shows exactly what a FIP
# "is" at the OVN layer: one NAT rule on the tenant router

# The router's gateway port is bound to a chassis — and §6a told us which node
# volunteers: compute01 has ovn-cms-options=enable-chassis-as-gw:
oc rsh -n openstack ovsdbserver-sb-0 ovn-sbctl show | grep -A3 cr-lrp
```

---

## 1. Namespace orientation ("where did everything go?")

**OSP 17 mental model:** everything ran on the controller as podman containers; `sudo podman ps` on controller-0 showed it all.
**RHOSO model:** services are pods spread across namespaces. Being in the wrong namespace is the #1 cause of "my resource doesn't exist."

### Steps: navigating projects

```bash
# Where am I right now?
oc project

# What namespaces exist?
oc get projects

# The four namespaces that matter, and what lives in each:
oc get pods -n openstack-operators   # The OPERATORS (controllers that reconcile CRs)
oc get pods -n openstack             # The SERVICES (galera, rabbitmq, keystone, nova-api, ovn...)
oc get pods -n openshift-operators   # Cluster-scoped operators installed via OLM (e.g. nmstate)
oc get pods -n openshift-gitops      # ArgoCD (if lab uses GitOps to manage CRs)
oc get pods -n metallb-system        # MetalLB speaker/controller pods
oc get pods -n openshift-nmstate     # nmstate handler pods (one per node)
```

### Key teaching point: operators own the pods

The **operator** (openstack-operators ns) watches CRs and creates/repairs the **service pods** (openstack ns). If a student edits a StatefulSet directly in `openstack`, the operator will revert it — config changes belong in the CRs.

**Exercise:** run `oc get pods` while in the wrong project, observe the confusing/empty output, then set the project explicitly:

```bash
oc project openstack
# or avoid statefulness entirely — recommended habit for runbooks:
oc get pods -n openstack
```

---

## 2. `oc describe` fundamentals

**OSP 17 mental model:** you read config files in `/var/lib/config-data/puppet-generated/...`.
**RHOSO model:** desired state lives in CRs; `oc describe` shows spec + status + **Events** in one human-readable view.

### Steps: reading a describe

```bash
# get = list view, describe = detail view
oc get pods -n openstack
oc describe pod openstack-galera-0 -n openstack
```

Walk students through the describe output top-to-bottom:

1. **Labels/Annotations** — used by operators and selectors
2. **Controlled By** — who owns this pod (StatefulSet → who owns *that*? Follow the chain up to the CR)
3. **Containers** — image, ports, mounts, resource requests/limits
4. **Conditions** — Ready/ContainersReady
5. **Events** — the goldmine; scheduling failures, image pulls, probe failures all land here

```bash
# Follow the ownership chain (the "who created this?" exercise)
oc describe pod openstack-galera-0 -n openstack | grep -A2 "Controlled By"
oc describe statefulset openstack-galera -n openstack | head -20

# describe works on ANY resource type, including OpenStack CRDs:
oc api-resources | grep openstack     # discover what CR types exist
# Note the SHORTNAMES column — these are teachable timesavers, verified here:
#   oscp = openstackcontrolplane, osdpns = openstackdataplanenodeset,
#   osdps = openstackdataplaneservice, osdpd = openstackdataplanedeployment
oc describe openstackcontrolplane -n openstack | less

# When describe is too verbose, get -o yaml + jsonpath is the surgical option:
oc get openstackcontrolplane -n openstack -o jsonpath='{.items[0].status.conditions[?(@.type=="Ready")]}' | jq
```

### Key teaching point: spec vs status

`describe` shows **desired state (Spec)** and **observed state (Status)** together. Day 2 troubleshooting is largely "find where Spec and Status disagree, then read Events."

---

## 3. MetalLB — how services get external IPs now

**OSP 17 mental model:** VIPs managed by Pacemaker + HAProxy on controllers.
**RHOSO model:** Pacemaker is gone. MetalLB announces LoadBalancer service IPs (L2 ARP or BGP) onto the isolated networks (internalapi, storage, tenant, external).

### Steps: MetalLB inventory

```bash
# The MetalLB configuration: pools of IPs and how they're advertised
oc get ipaddresspools -n metallb-system
oc describe ipaddresspool internalapi -n metallb-system
# Pools verified on this lab: ctlplane (172.22.0.80-90), internalapi (172.17.0.80-90),
# storage (172.18.0.80-90), tenant (172.19.0.80-90)
oc get l2advertisements -n metallb-system -o yaml

# Which OpenStack services consume MetalLB IPs?
oc get svc -n openstack -o wide | grep LoadBalancer

# The link between a service and its pool is an annotation:
oc describe svc rabbitmq -n openstack | grep -A4 metallb
#   metallb.io/ip-allocated-from-pool: internalapi
#   metallb.universe.tf/address-pool: internalapi
#   metallb.universe.tf/loadBalancerIPs: 172.17.0.85
```

### Exercise — trace both exposure paths for Keystone

RHOSO exposes each service **two different ways**, and only one of them uses a per-service
MetalLB IP. Start from the service catalog so students see both URLs side by side:

```bash
oc rsh -n openstack openstackclient openstack endpoint list --service identity
# | internal | https://keystone-internal.openstack.svc:5000                        |
# | public   | https://keystone-public-openstack.apps.<cluster-domain>             |
```

**Path A — the internal endpoint (this is the MetalLB one):**

```bash
# The Kubernetes service behind it is keystone-internal — type LoadBalancer with a MetalLB IP:
oc get svc keystone-internal -n openstack
# NAME                TYPE           CLUSTER-IP     EXTERNAL-IP
# keystone-internal   LoadBalancer   172.31.x.x     172.17.0.89

oc describe svc keystone-internal -n openstack | grep -A4 metallb
#   metallb.io/ip-allocated-from-pool: internalapi
#   metallb.universe.tf/address-pool: internalapi
#   metallb.universe.tf/loadBalancerIPs: 172.17.0.89

# Confirm that IP sits inside the pool's range:
oc describe ipaddresspool internalapi -n metallb-system | grep -A3 Addresses
```

> Side gotcha worth showing: `oc describe svc keystone` also "works" — but only because
> `oc describe` (unlike `oc get`) does **prefix matching** and silently describes both
> `keystone-internal` and `keystone-public`. If a grep of describe output ever shows
> conflicting values, check whether you matched more than one object.

Why does `keystone-internal` need an *external* IP at all? Because EDPM compute nodes are
**outside** the OpenShift cluster — they can't reach ClusterIPs or use cluster DNS. Name
resolution for the dataplane comes from the `dnsmasq-dns` service (note it in the TYPE
listing below: also a MetalLB LoadBalancer): EDPM nodes get that LB IP as their nameserver
and it resolves `keystone-internal.openstack.svc` to the MetalLB internalapi IP. Verified
on compute01: `/etc/resolv.conf` has `nameserver 172.22.0.89` (the dnsmasq-dns ctlplane
LB IP) and `getent hosts keystone-internal.openstack.svc` returns `172.17.0.89`. (Use
`getent`, not `dig` — dig isn't installed on EDPM nodes.) This dataplane-reachability
problem is *the*
reason MetalLB exists in RHOSO. (It's also why a wrong nameserver on a compute node —
e.g. DHCP overriding resolv.conf — breaks the entire dataplane: nothing can find the
control plane anymore.)

**Path B — the public endpoint (ClusterIP service + operator-created Route, NOT MetalLB):**

```bash
# keystone-public IS a service — but note the TYPE and the missing EXTERNAL-IP:
oc get svc keystone-public -n openstack
# NAME              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)
# keystone-public   ClusterIP   172.31.166.40   <none>        5000/TCP

# So how does traffic get in from outside? This annotation is the answer —
# it tells the openstack-operator to create a Route in front of this service:
oc describe svc keystone-public -n openstack | grep ingress_create
#   core.openstack.org/ingress_create: true

# The Route the operator created, terminating on that ClusterIP service:
oc get route keystone-public -n openstack
# HOST: keystone-public-openstack.apps.<cluster-domain>
oc describe route keystone-public -n openstack | grep -E "Service:|TLS"

# The hostname resolves to the cluster's shared ingress VIP — one wildcard *.apps
# address for every Route — not to a per-service MetalLB IP:
dig +short keystone-public-openstack.apps.<cluster-domain>
```

> **Don't panic if the dig answer looks unfamiliar — check your vantage point.**
> The `*.apps` wildcard is often published with **split-horizon DNS**: resolved from the
> bastion you may get a *public* edge IP (a cloud LB / NAT in front of the lab that
> forwards 443 to the ingress), while resolved from inside the environment you get the
> *internal* ingress VIP. Same Route, two front doors. Verify both views:
>
> ```bash
> # The cluster's own idea of its ingress VIP:
> oc get infrastructure cluster -o jsonpath='{.status.platformStatus}' | jq
> # "type": "BareMetal", "ingressIP": "10.10.10.101",
> # "apiServerInternalIP": "10.10.10.100",
> # "loadBalancer": { "type": "OpenShiftManagedDefault" }
>
> # Same name, two resolvers:
> dig +short keystone-public-openstack.apps.<cluster-domain>            # from the bastion
> oc rsh -n openstack openstackclient \
>   getent hosts keystone-public-openstack.apps.<cluster-domain>        # from in-cluster
> ```
>
> Note there is **no LoadBalancer service for the ingress itself** on this platform
> (`oc get svc -n openshift-ingress` shows only `router-internal-default`, a ClusterIP).
> `loadBalancer.type: OpenShiftManagedDefault` means **keepalived** on the cluster nodes
> holds the ingress VIP (.101) and API VIP (.100) — the routers bind directly to the
> host network. For OSP 17 admins: *keepalived VIPs* are the true successor to the
> Pacemaker-held VIPs for the platform's own entry points; **MetalLB** handles the
> per-service OpenStack endpoints on the isolated networks. Two different mechanisms,
> and knowing which one owns an IP tells you where to troubleshoot.

Common trap to point out explicitly: both `keystone-internal` and `keystone-public` services
exist, and the distinguishing tell is the **TYPE column**. `LoadBalancer` + `metallb.*`
annotations = per-service MetalLB IP on an isolated network (internal/dataplane-facing).
`ClusterIP` + `core.openstack.org/ingress_create: true` = fronted by an OpenShift Route
through the shared ingress VIP (public-facing). Traffic path for public:
client → ingress VIP → Route → `keystone-public` ClusterIP → keystone pod.

### Mapping exercise — predict the pattern, then verify

Have students list every service's type and predict which ones have Routes *before* checking.
Adding the EXTERNAL-IP column puts the MetalLB assignments in the same view:

```bash
oc get svc -n openstack -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,EXTERNAL-IP:'.status.loadBalancer.ingress[*].ip'
oc get routes -n openstack
```

Worksheet — have students complete this table for each service (first rows as examples):

| Service | Type | External IP | Exposure mechanism | Consumed by |
|---|---|---|---|---|
| keystone-internal | LoadBalancer | 172.17.0.89 (shared!) | MetalLB (internalapi pool) | EDPM nodes, in-cluster services |
| keystone-public | ClusterIP | — | Route → ingress VIP | External clients / bastion |
| dnsmasq-dns | LoadBalancer | 172.22.0.89 | MetalLB (**ctlplane** pool) | EDPM nodes (nameserver) |
| ovsdbserver-sb | ClusterIP | — | *(see §6a)* | ovn-controller on computes |
| rabbitmq-cell1 | | | | |
| glance-default-internal | | | | |
| horizon | | | | |
| openstack-galera | | | | |

The pattern that emerges (verified output from this lab):

* `*-internal` → `LoadBalancer` (MetalLB, dataplane-facing): keystone, neutron, nova,
  placement, cinder, glance-default, nova-metadata
* `*-public` → `ClusterIP` + Route: same list, plus `horizon` and
  `nova-novncproxy-cell1-public` (public-only services — no internal LB counterpart)
* Interesting exceptions to discuss:
  * `dnsmasq-dns` and `rabbitmq`/`rabbitmq-cell1` are `LoadBalancer` with no Route —
    pure dataplane infrastructure (DNS for EDPM nodes; AMQP for nova-compute/agents)
  * `ovsdbserver-nb`/`ovsdbserver-sb` are plain `ClusterIP` — yet ovn-controller on
    compute nodes must reach the SB DB. How? See §6a: the OVN DB pods attach directly
    to the internalapi network via a Multus secondary interface, a **third** exposure
    mechanism alongside MetalLB and Routes.
  * `openstack-galera` / `*-nodes` services are `ClusterIP` (headless, cluster-internal
    peering only — nothing outside the cluster talks to Galera directly)

**Sharp-eyed students will spot that the EXTERNAL-IP column repeats**: keystone, nova,
neutron, cinder, glance and nova-metadata `*-internal` services ALL show `172.17.0.89`.
That's the `metallb.universe.tf/allow-shared-ip: internalapi` annotation at work — the
internalapi pool is only 11 addresses (`172.17.0.80-90`), so all internal APIs share one
IP and are distinguished by port. RabbitMQ can't share (both clusters need 5671), so
`rabbitmq`/`rabbitmq-cell1` hold their own IPs (`.85`/`.86`). Discussion question: what
breaks if two services with the same port both request the shared IP?

### Key teaching point: who replaced the Pacemaker VIPs

This is the replacement for the Pacemaker VIP concept **for OpenStack service endpoints** (the platform's own API/ingress VIPs are keepalived-managed — see the note above) — <cite index="11-1">the RabbitMQ cluster gets LoadBalancer IPs from the MetalLB IPAddressPool via `metallb.universe.tf/address-pool` annotations, configurable through `podOverride` in the OpenStackControlPlane CR</cite>.

---

## 4. NNCP / nmstate — node networking without os-net-config (on OCP nodes)

**OSP 17 mental model:** `os-net-config` + templates rendered by director configure controller NICs.
**RHOSO model:** on **OpenShift worker nodes**, the nmstate operator applies declarative `NodeNetworkConfigurationPolicy` (NNCP) CRs — VLAN interfaces for internalapi/storage/tenant live here.
(Note for later: EDPM **compute** nodes still use `edpm_network_config`/os-net-config via Ansible — keep the two worlds distinct.)

### Steps — the three CR types

```bash
# 1. NNCP: the POLICY (desired state you wrote)
oc get nncp
oc describe nncp <policy-name>          # look at Status → Conditions: Available/Degraded

# 2. NNCE: the ENFORCEMENT (per-node result of applying the policy)
oc get nnce
oc describe nnce <node>.<policy-name>   # per-node success/failure + error messages

# 3. NNS: the STATE (what the node's network actually looks like right now)
oc get nns
oc get nns <node-name> -o yaml | less   # full observed interface/route/DNS state
```

### Exercise: NNCP-vs-reality drift check

```bash
# Extract just the VLAN interfaces the NNCP created on one worker:
oc get nns <node> -o jsonpath='{.status.currentState.interfaces[?(@.type=="vlan")].name}'
```

Compare against the NNCP spec — this is exactly the drift check used later in the OVN external-network scenario (Q5).

### Key teaching point: desired, applied, reality

NNCP is *desired*, NNCE is *did it apply*, NNS is *reality*. A Degraded NNCE with a clean NNCP means the policy is fine but a node couldn't apply it — read the NNCE message, don't stare at the policy.

---

## 5. Control plane configuration via describe

The single source of truth is the `OpenStackControlPlane` CR. Every service section supports the same pattern, including a `customServiceConfig` passthrough for raw INI config — <cite index="8-1">settings placed at a service's top-level template (e.g. `spec: cinder: template: customServiceConfig:`) apply to all of that service's components</cite>.

```bash
oc get openstackcontrolplane -n openstack
oc describe openstackcontrolplane openstack-control-plane -n openstack | less
# CR name verified on this lab: openstack-control-plane (shortname works too: oc describe oscp)
```

### 5a. Galera / MariaDB

<cite index="7-1">A typical deployment has two Galera clusters: `openstack` for all RHOSO services and `openstack-cell1` for the Compute cell database</cite> — point this out, it surprises OSP 17 admins who had one DB cluster.

```bash
# The high-level CRs the openstack-operator created:
oc get galera -n openstack
# NAME               READY   MESSAGE
# openstack          True    Setup complete
# openstack-cell1    True    Setup complete

# Describe shows the operator-level config: replicas, storage, TLS
oc describe galera openstack -n openstack
# Verified Spec from this lab (single-replica training env; production runs 3):
#   Replicas:         1
#   Storage Class:    ocs-external-storagecluster-ceph-rbd
#   Storage Request:  500M              <- PVC size per replica
#   Tls:
#     Ca Bundle Secret Name:  combined-ca-bundle
#     Secret Name:            cert-galera-openstack-svc
#   Root Database Secret:   openstack-mariadb-root-db-secret
# The Galera CR's own 'Secret:' field is EMPTY — the root credential comes from
# the Root Database Secret above (cell1 uses openstack-cell1-mariadb-root-db-secret).
# §7 exercise 7b follows this properly instead of assuming osp-secret.

# The same settings as expressed in the parent CR:
oc get openstackcontrolplane -n openstack -o jsonpath='{.items[0].spec.galera}' | jq

# Trace down the stack: CR -> StatefulSet -> Pods -> PVCs
oc describe statefulset openstack-galera -n openstack | grep -E "Replicas|Image|Mounts" 
oc get pvc -n openstack | grep galera

# Runtime verification (bridge to familiar Galera skills):
# Follow the CR to the right secret rather than hardcoding one (see §7):
ROOTSEC=$(oc get galera openstack -n openstack -o jsonpath='{.spec.rootDatabaseSecret}')
PASSWORD=$(oc get secret "$ROOTSEC" -n openstack -o jsonpath='{.data.DbRootPassword}' | base64 -d)
oc rsh -n openstack openstack-galera-0 \
  mysql -uroot -p"$PASSWORD" -e "SHOW STATUS LIKE 'wsrep_cluster_size';"
```

**Teaching point:** compare `Spec.Replicas` in the Galera CR against `wsrep_cluster_size` at runtime. Config vs reality, again.

### 5b. RabbitMQ

RabbitMQ is managed by a dedicated cluster operator, but the **CRD name has changed across
18.0 releases** (upstream `rabbitmqclusters.rabbitmq.com` in early builds → RHOSO's own
`rabbitmqs.rabbitmq.openstack.org` in current ones). This makes it the perfect place to teach
the discovery habit — never memorize CRD names, ask the API:

```bash
oc api-resources | grep -i rabbitmq

# Verified on this lab (18.0.21): kind RabbitMq, group rabbitmq.openstack.org.
# Like Galera, expect two instances — one per cell:
oc get rabbitmqs.rabbitmq.openstack.org -n openstack
# rabbitmq, rabbitmq-cell1

oc describe rabbitmqs.rabbitmq.openstack.org rabbitmq -n openstack
# Verified template values from this lab (via the parent CR's spec.rabbitmq):
#   Replicas:     1
#   Persistence:  Storage: 10Gi
#   Resources:    limits cpu=2 memory=2Gi, requests cpu=1 memory=2Gi
#   Override -> Service: the MetalLB annotations from section 3
#                (rabbitmq=172.17.0.85, rabbitmq-cell1=172.17.0.86)

# Same settings in the parent CR:
oc get openstackcontrolplane -n openstack -o jsonpath='{.items[0].spec.rabbitmq}' | jq

# Runtime verification:
oc rsh -n openstack rabbitmq-server-0 rabbitmqctl cluster_status
oc rsh -n openstack rabbitmq-server-0 rabbitmqctl list_queues name messages consumers
```

**Tie-in to your safe CR-modification scenario:** a low-risk describe-then-patch exercise is bumping rabbitmq memory limits or Galera `storageRequest` in a scratch copy of the CR — <cite index="3-1">the documented scale-tuning knobs are exactly these: rabbitmq-cell1 persistence/replicas/resources and the galera replicas/storageRequest sections of the OpenStackControlPlane CR</cite>. Even just walking the docs' recommended values against `describe` output makes a good exercise.

---

## 6. Dataplane configuration via describe

**OSP 17 mental model:** compute config came from director-rendered puppet/ansible; you read `/var/lib/config-data/...` on the node.
**RHOSO model:** dataplane config is declared in `OpenStackDataPlaneNodeSet` (what the nodes should be) + `OpenStackDataPlaneService` (what gets deployed) and executed by `OpenStackDataPlaneDeployment` (Ansible jobs). Compute services still run as **podman containers** on the EDPM node — that part will feel familiar.

```bash
oc get openstackdataplanenodesets -n openstack
oc describe openstackdataplanenodeset openstack-compute01 -n openstack | less
# Key sections to walk through:
#   Spec.Nodes            <- per-node: hostName, ansible host/IP, network fixed IPs
#   Spec.Node Template.Ansible.Ansible Vars   <- the edpm_* variables (this replaces your Heat parameters)
#   Spec.Services         <- ordered deploy list, verified: redhat, download-cache,
#                            bootstrap, configure-network, validate-network, install-os,
#                            configure-os, ssh-known-hosts, run-os, reboot-os,
#                            install-certs, ovn, neutron-metadata, libvirt, nova, telemetry
#   Status.Conditions     <- per-service deployment readiness

# The services themselves are CRs too:
oc get openstackdataplaneservices -n openstack
oc describe openstackdataplaneservice nova -n openstack
oc describe openstackdataplaneservice ovn -n openstack
```

### Getting onto a compute node

```bash
# Find the node's ansible IP straight from the nodeset:
oc get openstackdataplanenodeset openstack-compute01 -n openstack \
  -o jsonpath='{.spec.nodes}' | jq

# Lab shortcut — this environment pre-stages a key on the bastion, and 'compute01'
# resolves via the ctlplane search domain:
ssh -i /home/lab-user/.ssh/wk2v2key.pem cloud-user@compute01

# The teachable path (works in ANY RHOSO environment): the key the dataplane
# Ansible jobs themselves use lives in a secret, named in the nodeset's
# Spec.Node Template.Ansible SSH Private Key Secret:
oc get secret dataplane-ansible-ssh-private-key-secret -n openstack \
  -o jsonpath='{.data.ssh-privatekey}' | base64 -d > /tmp/edpm_key
chmod 600 /tmp/edpm_key
ssh -i /tmp/edpm_key cloud-user@172.22.0.100    # same node, operator's key
```

### 6a. OVN on the dataplane

Two places to inspect: the **declared** config in the NodeSet, and the **applied** config in the OVS database on the node.

```bash
# Declared (control plane side): the edpm_ovn_* ansible vars
oc get openstackdataplanenodeset openstack-compute01 -n openstack \
  -o jsonpath='{.spec.nodeTemplate.ansible.ansibleVars}' | jq | grep -i ovn
# Verified on this lab, only one OVN var is set explicitly:
#   edpm_ovn_bridge_mappings: datacentre:br-ex
# Other edpm_ovn_* knobs exist as role defaults in the osp.edpm collection and
# only appear in the nodeset when overridden — absence here means "default".
```

On the compute node itself:

```bash
sudo podman ps --filter name=ovn
# ovn_controller, ovn_metadata_agent

# The applied config lives in the OVS external_ids — the equivalent of the
# old THT NeutronBridgeMappings etc:
sudo ovs-vsctl get open . external_ids
# Verified keys on this lab:
#   ovn-remote="ssl:ovsdbserver-sb.openstack.svc:6642"  <- a DNS NAME (trace below)
#   ovn-encap-type=geneve, ovn-encap-ip=172.19.0.100    <- the node's TENANT network IP
#   ovn-bridge-mappings="datacentre:br-ex"              <- matches the nodeset var from above
#   ovn-cms-options=enable-chassis-as-gw                <- this compute IS a gateway chassis
#                                                          (directly relevant to scenario Q5!)

sudo ovs-vsctl list-br            # br-int, br-ex (per bridge mappings)
sudo podman logs --tail 50 ovn_controller
```

**Teaching point / cross-section exercise:** how does the compute reach
`ovsdbserver-sb.openstack.svc`? Notably *not* via MetalLB — §3's TYPE listing showed
`ovsdbserver-sb` is a plain `ClusterIP` service, unreachable from EDPM. Two things
combine instead: `dnsmasq-dns` resolves the name, and the answer is the OVN DB pod's
**Multus secondary interface** on internalapi. Trace all three hops from the compute:

```bash
# 1. Who answers DNS for this node? (verified: 172.22.0.89 = dnsmasq-dns ctlplane LB IP)
cat /etc/resolv.conf
# 2. What does the name resolve to? (dig isn't installed on EDPM nodes — use getent)
getent hosts ovsdbserver-sb.openstack.svc
# 3. Confirm that IP is the SB DB pod's Multus internalapi attachment:
oc get pod ovsdbserver-sb-0 -n openstack \
  -o jsonpath='{.metadata.annotations.k8s\.v1\.cni\.cncf\.io/network-status}' | jq
```

This gives students the complete map of the **three exposure mechanisms** on the
internalapi network: MetalLB LoadBalancer IPs (API services, RabbitMQ, dnsmasq),
Multus-attached pod interfaces (OVN DBs), and — for public traffic only — Routes
through the ingress VIP. All three came up in §3; this closes the loop from the
dataplane side.

### 6b. Nova on the dataplane

```bash
# Declared: which nova service variant is in the nodeset, and any custom config
oc describe openstackdataplaneservice nova -n openstack
# Verified Spec fields: Data Sources (Secret Refs + Config Map Refs it mounts),
#   Edpm Service Type: nova, Playbook: osp.edpm.nova
# (the ovn service: Edpm Service Type: ovn, Playbook: osp.edpm.ovn)

# Nova config reaches the dataplane as SECRETS listed in the service's Data Sources
# (verified: no nova ConfigMaps exist in this lab; the documented `nova-extra-config`
# ConfigMap only appears once an operator creates it for custom config):
oc get secrets -n openstack | grep nova
```

On the compute node:

```bash
sudo podman ps -a --filter name=nova
# Verified: nova_compute (Up) and nova_compute_init (Exited 0 — a bootstrap
# container; Exited is its NORMAL state, don't "fix" it).
#
# Where's libvirt? An architecture change from OSP 17: libvirt is NOT a container
# in RHOSO 18 — virtqemud & friends run as host systemd services grouped under
# edpm_libvirt.target:
systemctl list-dependencies edpm_libvirt.target
systemctl status virtqemud

# systemd manages the containers (this replaces the OSP17 tripleo_* units):
sudo systemctl list-units 'edpm_*'
sudo systemctl status edpm_nova_compute

# Rendered config on disk — the successor to /var/lib/config-data.
# Verified path: /var/lib/openstack/nova/ (NOT .../config/nova/):
sudo ls /var/lib/openstack/nova/
#   01-nova.conf                <- deployment-wide config
#   02-nova-host-specific.conf  <- this host's overlay: my_ip, host, live-migration TLS
#   nova-blank.conf, nova-compute-config.json
# Config layering exercise: compare what lives in 01- vs 02- and discuss why the
# split exists (same nodeset, per-host identity):
sudo grep -A3 '\[DEFAULT\]' /var/lib/openstack/nova/02-nova-host-specific.conf

# Runtime checks:
sudo podman logs --tail 50 nova_compute
sudo podman exec nova_compute nova-compute --version
```

Then close the loop from the control plane:

```bash
oc rsh -n openstack openstackclient openstack compute service list
oc rsh -n openstack openstackclient openstack hypervisor list
```

**Teaching point:** three layers to reconcile — NodeSet CR (intent) → rendered config files on the node (materialization) → `openstack compute service list` (registration). Same north-to-south pattern as your Q5 OVN scenario.

---

## 7. Secrets — where credentials and rendered config actually live

**OSP 17 mental model:** passwords lived in `~/overcloudrc`, `tripleo-passwords.yaml`, and
rendered puppet hieradata on the controller; you `grep`ped config files on disk.
**RHOSO model:** every credential is a Kubernetes Secret in the `openstack` namespace, and
*rendered service config is also delivered as Secrets*. Reading them is a daily Day 2 skill;
editing the wrong one is a daily Day 2 mistake.

### The eight kinds of secret in this namespace

`oc get secrets -n openstack` returns well over a hundred entries. They are not a flat pile —
every one belongs to one of these families (verified inventory from this lab):

| Family | Examples | What it's for |
|---|---|---|
| **Master password secret** | `osp-secret` | One secret, many keys; every service CR points at it |
| **Galera root** | `openstack-mariadb-root-db-secret`, `openstack-cell1-mariadb-root-db-secret` | DB root per Galera cluster |
| **Per-service DB accounts** | `nova-api-db-secret`, `nova-cell1-db-secret`, `neutron-db-secret`, `keystone-db-secret` | Least-privilege DB creds, paired with `MariaDBAccount` CRs |
| **RabbitMQ transport URLs** | `rabbitmq-transport-url-nova-cell1-transport`, `...-neutron-neutron-transport` | Full `rabbit://user:pass@host` — credentials **inside a URL** |
| **RabbitMQ users** | `rabbitmq-default-user`, `rabbitmq-cell1-default-user`, `*-erlang-cookie` | Broker admin creds and clustering cookie |
| **TLS material** | `cert-*-svc`, `cert-*-route`, `rootca-internal`, `rootca-ovn`, `rootca-libvirt`, `combined-ca-bundle` | Service certs and the CA bundle every pod mounts |
| **Rendered config & scripts** | `nova-api-config-data`, `nova-cell1-compute-config`, `neutron-config`, `*-scripts` | **The actual .conf files**, operator-generated |
| **SSH / hypervisor keys** | `dataplane-ansible-ssh-private-key-secret`, `nova-migration-ssh-key`, `libvirt-secret` | Node access and live-migration |

Plus one family to learn to *ignore*: `*-dockercfg-*`, `builder-*`, `deployer-*`,
`default-dockercfg-*` are ServiceAccount image-pull tokens. Filter them out:

```bash
oc get secrets -n openstack -o name | grep -v dockercfg | wc -l
oc get secrets -n openstack -o name | grep -E 'db-secret|transport-url' | sort
```

### Four rules for handling secrets on a live cloud

1. **Never edit an operator-managed secret to change behaviour.** The operator regenerates
   it from the CR on the next reconcile and your change vanishes. Config changes go in the
   CR (§9 shows this end to end). Editing secrets directly is for break-glass only.
2. **Discover keys, don't guess them.** Key names differ between secrets and across releases:
   ```bash
   oc get secret osp-secret -n openstack -o jsonpath='{.data}' | jq -r 'keys[]'
   oc get secret nova-cell1-db-secret -n openstack -o jsonpath='{.data}' | jq -r 'keys[]'
   ```
3. **Decode one key at a time, never the whole secret.** `-o yaml` on a secret puts every
   credential in your scrollback, your tmux logs, and your screen share.
4. **Compare hashes instead of printing values** when you only need to answer "do these
   match?" — see exercise 7a.

### Exercise 7a — trace one password from CR to running service (without printing it)

The CR declares *which key* it reads via `passwordSelectors`. Follow that chain:

```bash
# 1. Which secret, and which key inside it, does nova use?
oc get oscp -n openstack -o jsonpath='{.items[0].spec.nova.template.secret}'; echo
oc get oscp -n openstack -o jsonpath='{.items[0].spec.nova.template.passwordSelectors}' | jq
# verified in this lab: secret=osp-secret,
#   passwordSelectors = { "service": "NovaPassword",
#                         "metadataSecret": "MetadataSecret",
#                         "prefixMetadataCellsSecret": "MetadataCellsSecret" }

# 2. Fingerprint the value WITHOUT displaying it:
oc get secret osp-secret -n openstack -o jsonpath='{.data.NovaPassword}' \
  | base64 -d | sha256sum

# 3. Fingerprint what keystone actually holds for the nova service user, then compare
#    the two hashes by eye. Equal hashes = the credential propagated correctly.
```

**Teaching point:** `osp-secret` is the single source for service passwords, and each service
CR names the key it consumes. When a service reports 401 against keystone, this chain —
CR selector → secret key → running config — is where the break is, and hashes let you
verify it in a shared terminal without leaking anything.

### Exercise 7b — print DB state around VMs (nova)

This is the bread-and-butter Day 2 pattern: the API says one thing, and you need the
database's version of events. Retrieve creds from the secret the CR points at, then query.

```bash
# The Galera CR names its own root secret — don't assume osp-secret:
oc get galera openstack-cell1 -n openstack -o jsonpath='{.spec.rootDatabaseSecret}'; echo
# verified: openstack-cell1-mariadb-root-db-secret  (and openstack-mariadb-root-db-secret
# for the 'openstack' cluster). Find the key name, then pull the value into a variable:
oc get secret openstack-cell1-mariadb-root-db-secret -n openstack \
  -o jsonpath='{.data}' | jq -r 'keys[]'

CELL1_PW=$(oc get secret openstack-cell1-mariadb-root-db-secret -n openstack \
  -o jsonpath='{.data.DbRootPassword}' | base64 -d)     # adjust key per the output above

# Helper: run read-only SQL against the cell1 Galera pod
cell1sql() { oc rsh -n openstack openstack-cell1-galera-0 \
  mysql -uroot -p"$CELL1_PW" -N -e "$1"; }
```

> **Schema first, queries second.** Column names shift between releases. If a query below
> errors, don't guess — ask the database: `cell1sql "use nova_cell1; describe instances;"`
> and `cell1sql "show databases;"`. Teaching students *that* habit outlives any query I write.

```bash
# What the scheduler placed, and its current state machine position:
cell1sql "use nova_cell1; select uuid, display_name, host, vm_state, task_state,
          power_state, deleted from instances order by created_at desc limit 10;"

# The single hypervisor's resource accounting — ground truth behind 'hypervisor list':
cell1sql "use nova_cell1; select host, hypervisor_hostname, running_vms, vcpus_used,
          memory_mb_used, free_disk_gb from compute_nodes;"

# Agent liveness, including the forced_down flag that survives a reboot:
cell1sql "use nova_cell1; select host, binary, disabled, forced_down, updated_at
          from services;"
```

The API-side database lives on the *other* Galera cluster, and holds the cell routing table:

```bash
API_PW=$(oc get secret openstack-mariadb-root-db-secret -n openstack \
  -o jsonpath='{.data.DbRootPassword}' | base64 -d)     # adjust key per keys[] output
apisql() { oc rsh -n openstack openstack-galera-0 mysql -uroot -p"$API_PW" -N -e "$1"; }

# Which instance lives in which cell:
apisql "use nova_api; select instance_uuid, cell_id, project_id from instance_mappings
        order by created_at desc limit 10;"

# The cell map itself — note what's stored in these columns:
apisql "use nova_api; select id, name, disabled from cell_mappings;"
```

**Two teaching points from that last query.** First, `cell_mappings` also contains
`transport_url` and `database_connection` columns with **embedded credentials** — which is
why `select *` on this table is a screen-share hazard, and why the secrets in §7's table
have DB-resident twins. Second, compare each result with its API view:

```bash
oc rsh -n openstack openstackclient openstack server list --long
oc rsh -n openstack openstackclient openstack hypervisor list
oc rsh -n openstack openstackclient openstack compute service list
```

When the DB and API disagree, you've found the bug: a stale `instance_mappings` row, a
`forced_down` service, or a conductor that can't reach the cell. **Never `UPDATE` or
`DELETE` here** — DB surgery is a support-directed action, and the operator has no idea
you did it.

### Exercise 7c — print DB state around networks (neutron), then compare to OVN

Neutron's database lives on the **`openstack`** cluster (not cell1), so reuse `apisql`:

```bash
apisql "show databases;"          # confirm the neutron DB name before querying

apisql "use neutron; select id, name, network_type, physical_network, segmentation_id
        from networks join networksegments on networks.id=networksegments.network_id;"

# Ports belonging to VMs, with their binding state:
apisql "use neutron; select id, device_owner, device_id, mac_address, status
        from ports where device_owner like 'compute:%';"

apisql "use neutron; select ip_address, port_id from ipallocations;"

apisql "use neutron; select floating_ip_address, fixed_ip_address, fixed_port_id, status
        from floatingips;"
```

Now walk the same objects down the stack — the north-to-south method from scenario Q5:

```bash
# Layer 2 of 3: neutron's intent, translated into OVN logical topology
oc rsh -n openstack ovsdbserver-nb-0 ovn-nbctl show
oc rsh -n openstack ovsdbserver-nb-0 ovn-nbctl list logical_switch_port | head -40

# Layer 3 of 3: what actually exists on the one hypervisor
ssh -i /home/lab-user/.ssh/wk2v2key.pem cloud-user@compute01 \
  'sudo ovs-vsctl show | grep -A3 tap'
```

**Key insight to state explicitly:** neutron's MySQL rows are *intent*, the OVN northbound
DB is the *translation*, and OVS on compute01 is *reality*. Three layers, and a port that
exists in neutron but has no logical switch port — or has one with no chassis binding — tells
you precisely which component stopped doing its job.

*Single-hypervisor note:* with one compute, every port binds to the same chassis
(`system-id=d4997801-844a-4081-a357-bf580a99cff1`), which makes these joins easy to read.
On a multi-compute cloud the same queries need a `host`/chassis column in every comparison —
worth calling out so students don't build single-node habits.

---

## 8. Log collection during troubleshooting

**OSP 17 mental model:** `sosreport` on each node, plus `/var/log/containers/<service>/*.log`
on the controller.
**RHOSO model:** the cloud is split across two worlds and they need *different* tools —
`oc logs` / `must-gather` for the OpenShift-hosted control plane, and journald / `podman logs`
/ `sos report` on the EDPM nodes. Knowing which side a service lives on is the first
troubleshooting decision you make.

### Steps: control plane logs with `oc logs`

```bash
# Multi-container pods are the rule, not the exception. ALWAYS list containers first:
oc get pod nova-api-0 -n openstack -o jsonpath='{.spec.containers[*].name}'; echo
oc get pod neutron-5677ffb96c-fg88j -n openstack \
  -o jsonpath='{.spec.containers[*].name}'; echo
# verified: nova-api-0 and neutron both run 2/2 — 'oc logs' without -c is ambiguous

oc logs -n openstack nova-api-0 -c nova-api --tail=50 --timestamps
oc logs -n openstack nova-api-0 -c nova-api --since=15m | grep -i error

# The single most useful flag for a CrashLoopBackOff: the log of the DEAD container
oc logs -n openstack nova-api-0 -c nova-api --previous --tail=100
```

### Exercise 8a — read the restart counts, then explain them

```bash
oc get pods -n openstack --sort-by='.status.containerStatuses[0].restartCount' | tail -15
```

In this lab that returns eye-watering numbers (`nova-api-0` and `neutron` in the hundreds)
with a *recent* last-restart time. Students will conclude the cloud is broken. Have them
prove otherwise:

```bash
oc get pod nova-api-0 -n openstack -o jsonpath='{.status.containerStatuses[*].lastState}' | jq
oc get events -n openstack --sort-by=.lastTimestamp | tail -20
oc describe pod nova-api-0 -n openstack | sed -n '/Conditions:/,/Volumes:/p'
```

**Teaching point:** high `RESTARTS` on a lab cluster that auto-shuts-down nightly is an
artifact of the shutdown cycle, not a fault. Judge health by `READY`, the `Conditions`
block, and whether the *current* container is stable — never by a cumulative counter. This
is also why `--previous` matters: the interesting log is usually in the container that died.

### Exercise 8b — one VM boot, followed across five components

With a single hypervisor this correlation is deterministic, which makes it a good teaching
exercise. Boot a VM (§0 Case 1) and follow the request:

```bash
# 1. API receives it
oc logs -n openstack nova-api-0 -c nova-api --since=5m | grep -i 'POST /v2.1'
# 2. Scheduler picks the (only) host
oc logs -n openstack nova-scheduler-0 --since=5m | tail -20
# 3. Conductor hands off to the cell
oc logs -n openstack nova-cell1-conductor-0 --since=5m | tail -20
# 4. The compute actually builds it — different world, different tool:
ssh -i /home/lab-user/.ssh/wk2v2key.pem cloud-user@compute01 \
  'sudo journalctl -u edpm_nova_compute --since "5 min ago" | tail -40'
# 5. Networking gets wired on the node
ssh -i /home/lab-user/.ssh/wk2v2key.pem cloud-user@compute01 \
  'sudo journalctl -u edpm_ovn_controller --since "5 min ago" | tail -20'
```

### Steps: EDPM node logs (the other world)

Verified units and containers on compute01:

```bash
ssh -i /home/lab-user/.ssh/wk2v2key.pem cloud-user@compute01

# systemd is the supervisor; these are the OSP17 tripleo_* units' successors:
systemctl list-units 'edpm_*' --no-pager
#   edpm_nova_compute.service        edpm_ovn_controller.service
#   edpm_ovn_metadata_agent.service  edpm_ceilometer_agent_compute.service
#   edpm_libvirt.target              edpm_libvirt_guests.service
#   edpm_node_exporter.service       edpm_podman_exporter.service
#   edpm_openstack_network_exporter.service

sudo journalctl -u edpm_nova_compute -f              # follow
sudo journalctl -u edpm_nova_compute --since today --no-pager | grep -i error
sudo journalctl -u edpm_libvirt_guests -n 50         # libvirt is a HOST service (§6b)

# Equivalent view straight from the container runtime:
sudo podman logs --tail 100 nova_compute
sudo podman logs --tail 100 ovn_controller

# Does this build ALSO write log files? Confirm rather than assume:
sudo ls /var/log/containers/ 2>/dev/null
sudo ls /var/log/openstack/  2>/dev/null
```

**OSP 17 bridge worth stating out loud:** `sos report` is still the right tool — but only for
the EDPM nodes. It knows nothing about the control plane now, because the control plane isn't
on a node you can log into:

```bash
sudo sos report --batch --case-id lab   # on compute01
```

### Exercise 8c — must-gather, then find what you already read inside it

```bash
# Cluster-wide OpenShift state (nodes, operators, events, CR definitions):
oc adm must-gather --dest-dir=/tmp/mg-core

# The OpenStack-aware collection (service configs, CRs, OVN/DB state, EDPM reach-in).
# Confirm the current image reference from the RHOSO docs for your 18.0.z before running:
oc adm must-gather --image=<rhoso-openstack-must-gather-image> --dest-dir=/tmp/mg-osp
```

Then run the comparison that makes must-gather stick:

```bash
cd /tmp/mg-osp
find . -type d -maxdepth 3 | head -40                  # learn the tree shape
find . -path '*nova-api*' -name '*.log' | head         # the log from exercise 8a
find . -name '*.yaml' -path '*openstackcontrolplane*'  # the CR from §5
```

Have students answer three questions in writing:

| Question | Why it matters |
|---|---|
| Find the same `nova-api` log you read with `oc logs -c nova-api`. Is the `--previous` (dead container) log in there too? | Sets expectations for what a support case can actually see |
| Name three things in must-gather you **cannot** get from `oc logs` | CR specs, cluster events, operator versions, resource state at collection time |
| Name something on compute01 that is **not** in the OpenShift must-gather | EDPM journald/podman logs — that's what `sos report` is for |

> ⚠ **Alignment pending.** You asked that these exercises line up with the `oc adm must-gather`
> guide you translated earlier — that document isn't in this session, so the tree paths and the
> must-gather image reference above are deliberately left generic. Re-upload it and I'll pin the
> exact directory layout, image string, and terminology to match your guide, and cross-reference
> each §7/§8 exercise to the matching section in it.

### Key teaching point: three collection tools, three scopes

| Tool | Scope | Use when |
|---|---|---|
| `oc logs` (± `-c`, `--previous`) | One container, live | Interactive troubleshooting, now |
| `oc adm must-gather` | Whole OpenShift-hosted control plane | Support cases, point-in-time snapshot |
| `journalctl` / `podman logs` / `sos report` | One EDPM node | Anything on the compute side |

The failure mode to inoculate against: spending twenty minutes searching a must-gather for
compute logs that were never in it.

---

## 9. Change exercise — nova notifications, watched live

This is the capstone configuration exercise. It is deliberately built so students **see the
reconciliation happen** rather than reading about it, and it exercises the two *different*
change paths that trip up every OSP 17 operator:

* **Control plane** → patch the `OpenStackControlPlane` CR, operator restarts pods.
* **Dataplane** → publish config, then run an `OpenStackDataPlaneDeployment` (Ansible) to
  push it to the node.

The target config, applied to both halves:

```ini
[oslo_messaging_notifications]
driver = messagingv2
topics = notifications

[notifications]
notification_format = both
```

> **Why both halves.** The three events this lab consumes —
> `compute.instance.create.start`, `compute.instance.create.end`,
> `compute.instance.delete.start` — are emitted by **nova-compute**, which runs on the EDPM
> node. Patching only the control plane CR gives you notifications from `nova-api` and friends
> but **not** these three. The dataplane half is the one that makes the watcher light up, and
> discovering that ordering is half the lesson. `notification_format = both` matters for the
> same reason: it guarantees the legacy `compute.instance.*` events are emitted alongside the
> versioned `instance.*` ones.

### Step 0 — the tmux cockpit

Four panes, so the change and its effects are visible simultaneously:

```bash
tmux new -s nova-notify
# Ctrl-b %   (split vertical)      Ctrl-b "   (split horizontal)
# Ctrl-b o   (cycle panes)         Ctrl-b z   (zoom one pane)
```

| Pane | Where | Command |
|---|---|---|
| 1 | compute01 | `sudo journalctl -u edpm_nova_compute -f` |
| 2 | compute01 | `watch -n2 'ls -l /var/lib/openstack/nova/; sudo podman ps --filter name=nova_compute --format "{{.Names}} {{.Status}}"'` |
| 3 | bastion | where you make the changes (`oc patch`, `oc create`, deployments) |
| 4 | bastion | the notification watcher (Step 5) |

Pane 2 is the payoff pane: students watch a new config file appear **and** `nova_compute`'s
uptime reset to seconds, which is reconciliation made visible.

### Step 1 — control plane: patch the CR

Verified structural gotcha: nova has **no** `spec.nova.template.customServiceConfig`. The
field exists only on the individual service templates, so a patch aimed at the template root
silently does nothing:

```bash
# Confirm for yourself which templates accept it:
oc get oscp -n openstack -o jsonpath='{.items[0].spec.nova.template}' | jq 'keys'
# apiServiceTemplate, schedulerServiceTemplate, metadataServiceTemplate,
# cellTemplates.{cell0,cell1}.conductorServiceTemplate  <- each has customServiceConfig

NOTIFY='[oslo_messaging_notifications]
driver = messagingv2
topics = notifications

[notifications]
notification_format = both
'

oc patch oscp openstack-control-plane -n openstack --type merge -p "$(cat <<EOF
{"spec":{"nova":{"template":{
  "apiServiceTemplate":{"customServiceConfig":"${NOTIFY//$'\n'/\\n}"},
  "schedulerServiceTemplate":{"customServiceConfig":"${NOTIFY//$'\n'/\\n}"},
  "cellTemplates":{"cell1":{"conductorServiceTemplate":{"customServiceConfig":"${NOTIFY//$'\n'/\\n}"}}}
}}}}
EOF
)"
```

Watch the operator react (pane 3):

```bash
oc get pods -n openstack -w | grep -E 'nova-api|nova-scheduler|nova-cell1-conductor'
oc get oscp -n openstack -o jsonpath='{.items[0].status.conditions}' | jq '.[] | select(.type=="Ready")'
```

### Step 2 — confirm the setting inside the nova-api pod

Two views: the rendered Secret the operator produced, and the file the process actually reads.

```bash
# The operator writes customServiceConfig into the service's config-data Secret.
# Discover the key names rather than assuming them:
oc get secret nova-api-config-data -n openstack -o jsonpath='{.data}' | jq -r 'keys[]'

# Then inside the running pod — find the config directory, then grep it:
oc rsh -n openstack nova-api-0 -c nova-api sh -c 'ls /etc/nova/ /etc/nova/nova.conf.d/ 2>/dev/null'
oc rsh -n openstack nova-api-0 -c nova-api sh -c \
  'grep -rn -A2 "oslo_messaging_notifications\|notification_format" /etc/nova/ 2>/dev/null'
```

**Teaching point:** `customServiceConfig` does not overwrite `nova.conf`; it lands as an
*additional* numbered file, and oslo merges them in lexical order — later files win. That is
the same layering the compute node showed in §6b (`01-nova.conf` then
`02-nova-host-specific.conf`).

### Step 3 — dataplane: the half that produces the events

The `nova` `OpenStackDataPlaneService` already declares an **optional** ConfigMap hook
(verified in its `Data Sources`: `Config Map Ref: nova-extra-config, Optional: true`). It
doesn't exist yet — creating it is the supported way in:

```bash
cat > /tmp/25-nova-extra.conf <<'EOF'
[oslo_messaging_notifications]
driver = messagingv2
topics = notifications

[notifications]
notification_format = both
EOF

oc create configmap nova-extra-config -n openstack \
  --from-file=25-nova-extra.conf=/tmp/25-nova-extra.conf

# The ConfigMap alone changes nothing — Ansible has to run. Target ONLY the nova
# service, the same servicesOverride pattern used for the ovn fix:
cat <<'EOF' | oc apply -f -
apiVersion: dataplane.openstack.org/v1beta1
kind: OpenStackDataPlaneDeployment
metadata:
  name: nova-notify-rollout
  namespace: openstack
spec:
  nodeSets:
    - openstack-compute01
  servicesOverride:
    - nova
EOF

# Follow it:
oc get openstackdataplanedeployment nova-notify-rollout -n openstack -w
oc logs -n openstack -l openstackdataplanedeployment=nova-notify-rollout -f --tail=20
```

In pane 2 the file appears as `25-nova-extra.conf` alongside `01-`/`02-`, and `nova_compute`
restarts. In pane 1 the journal shows the service coming back up. Confirm on the node:

```bash
sudo grep -rn 'notification' /var/lib/openstack/nova/
sudo podman exec nova_compute grep -rn 'notification_format' /etc/nova/ 2>/dev/null
```

### Step 4 — retrieve connection details and verify RabbitMQ

The compute talks to the **cell1** broker, not the top-level one (verified:
`cellTemplates.cell1.messagingBus.cluster = rabbitmq-cell1`, MetalLB IP `172.17.0.86`;
the `rabbitmq` cluster on `.85` serves the API-level services). Get the URL from the
transport secret — note it embeds the password, so keep it in a variable:

```bash
oc get secret rabbitmq-transport-url-nova-cell1-transport -n openstack \
  -o jsonpath='{.data}' | jq -r 'keys[]'
TRANSPORT=$(oc get secret rabbitmq-transport-url-nova-cell1-transport -n openstack \
  -o jsonpath='{.data.transport_url}' | base64 -d)      # adjust key per keys[] output

# Broker state — the exchange and queues nova just started using:
oc rsh -n openstack rabbitmq-cell1-server-0 rabbitmqctl cluster_status
oc rsh -n openstack rabbitmq-cell1-server-0 rabbitmqctl list_exchanges | grep -i nova
oc rsh -n openstack rabbitmq-cell1-server-0 rabbitmqctl list_queues name messages consumers
oc rsh -n openstack rabbitmq-cell1-server-0 rabbitmqctl list_bindings | grep -i notif
```

**Expect `notifications.info` to already have a consumer: ceilometer.** Telemetry is deployed
here (`ceilometer_agent_compute` on the node, ceilometer pods in the namespace). This is the
most important operational point in the module: **do not attach your listener to
`notifications.info` itself** — a second consumer on that queue would round-robin messages and
silently steal half of ceilometer's telemetry. The watcher instead declares its **own** queue
bound to the same exchange and routing key, so it gets copies.

### Step 5 — consume the events with the kombu watcher

The bastion has no route to the internalapi network (verified: only `10.0.2.0/24` and
`192.168.0.0/16`), so reach the broker through the API server:

```bash
pip install --user kombu
oc port-forward -n openstack svc/rabbitmq-cell1 5671:5671 &

# Rebuild the URL against the forwarded port, reusing creds from $TRANSPORT:
# (amqps://<user>:<pass>@127.0.0.1:5671//)
export NOVA_AMQP_URL="amqps://$(python3 - <<'EOF'
import os,urllib.parse as u
p=u.urlparse(os.environ['TRANSPORT'].replace('rabbit://','amqp://').split(',')[0])
print(f"{p.username}:{p.password}")
EOF
)@127.0.0.1:5671//"

./nova-notification-watcher.py --selftest        # parsing/logging check, no broker
./nova-notification-watcher.py --insecure        # TLS SAN can't match 127.0.0.1
```

Then in another pane, drive the lifecycle:

```bash
oc rsh -n openstack openstackclient openstack server create \
  --flavor m1.tiny --image cirros --network private vm3
oc rsh -n openstack openstackclient openstack server delete vm3
```

Expected in `nova-notifications.log`:

```
BUILD-START  instance=<uuid> name=vm3 state=building task=spawning host=compute01... flavor=m1.tiny
BUILD-END    instance=<uuid> name=vm3 state=active   task=-        host=compute01... flavor=m1.tiny
DELETE-START instance=<uuid> name=vm3 state=active   task=deleting host=compute01...
```

Cross-check the same three moments in pane 1's `journalctl -u edpm_nova_compute` and in
`rabbitmqctl list_queues` (message counts moving). Same event, three vantage points.

*Troubleshooting the watcher itself — all good teaching moments:*

| Symptom | Cause |
|---|---|
| Connects, logs nothing | Dataplane half (Step 3) not applied — nova-compute isn't emitting |
| `PRECONDITION_FAILED` / 406 on declare | Exchange durability mismatch — retry with `--durable` |
| TLS handshake failure | Missing `--insecure` with port-forward, or wrong `--cafile` |
| Events appear but ceilometer alarms go quiet | You bound to `notifications.info` instead of your own queue |

### Step 6 — roll it back, and prove the rollback

Leaving notification traffic on in a lab is fine, but rehearsing the revert teaches that
both paths are reversible:

```bash
# Control plane: empty the fields
oc patch oscp openstack-control-plane -n openstack --type merge -p \
  '{"spec":{"nova":{"template":{"apiServiceTemplate":{"customServiceConfig":""},
   "schedulerServiceTemplate":{"customServiceConfig":""},
   "cellTemplates":{"cell1":{"conductorServiceTemplate":{"customServiceConfig":""}}}}}}}'

# Dataplane: remove the ConfigMap, then re-run Ansible so the node loses the file
oc delete configmap nova-extra-config -n openstack
# re-apply an OpenStackDataPlaneDeployment with servicesOverride: [nova] and a new name
sudo ls /var/lib/openstack/nova/     # on compute01: 25-nova-extra.conf is gone
```

### Extension ideas for the same cockpit

* **Versioned notifications:** bind the watcher to `versioned_notifications.info` as well
  (`--routing-key versioned_notifications.info`) and compare payload shapes — this is the
  format Watcher/telemetry consumers are moving to.
* **Break it on purpose:** point `topics` at a nonexistent topic, redeploy, and have students
  diagnose "no events" using `list_bindings` and `list_exchanges`.
* **Reconciliation proof:** hand-edit `/var/lib/openstack/nova/25-nova-extra.conf` on the node,
  then re-run the deployment and watch Ansible overwrite it — the dataplane equivalent of the
  "don't edit the StatefulSet" lesson.
* **Single-hypervisor limits:** every event carries the same `host`. Note for students that on
  a multi-compute cloud the `host` field is what you'd filter on, and that migration
  notifications (`compute.instance.live_migration.*`) can't be demonstrated here at all.

---

## 10. Suggested lab flow / ordering

0. Sanity Cases 1 & 2 (§0) — 25 min; proves the environment and previews every layer
1. Namespaces (§1) — 15 min, sets the map
2. describe fundamentals + ownership chain (§2) — 15 min
3. Control plane: Galera then RabbitMQ (§5) — 25 min
4. MetalLB (§3) — 15 min (after §5 so services already make sense)
5. NNCP/nmstate (§4) — 15 min
6. Dataplane: nodeset → SSH → OVN → Nova (§6) — 30 min
7. Secrets + DB state exercises (§7) — 30 min (needs §5 and §6 first)
8. Log collection and must-gather (§8) — 25 min
9. Nova notification change exercise (§9) — 45 min; the tmux cockpit makes this the
   most memorable hour of the class, and it consumes §7 (secrets), §8 (logs) and §6
   (dataplane redeploy) all at once
10. Capstone: your Q5 external-network scenario — it exercises every section above.
