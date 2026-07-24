# Disable gateway SNAT and separate VTEP IPAM

## Overview

This configuration preserves pod source IPs at the OVN gateway routers and
uses separate address pools for the host-facing network and VTEP transport.
An external service, such as F5 TMM, can then apply SNAT for pod egress.

The host pool supplies addresses for the host PF, OVN gateway, `br-ovn`, and
HBN's internal network. The VTEP pool supplies a separate point-to-point link
between HBN and `br-vtep` on each DPU. This keeps Geneve transport addressing
separate from the network used to reach the external SNAT service.

The topology below is an example for two workers. TMM is an illustrative SNAT
hop; its deployment and SNAT policy are configured separately. Choose the
subnets, interface names, and external routing for your own setup.

## Disable SNAT in OVN-Kubernetes

Enable `extendedFeatures.disableGatewayRouterSNAT` in the OVN DPU service's
Helm values. This sets both `OVN_DISABLE_SNAT_GATEWAY_ROUTERS` and
`OVN_DISABLE_SNAT_MULTIPLE_GWS` to `true`:

```yaml
values:
  extendedFeatures:
    disableGatewayRouterSNAT: true
  global:
    enableEgressIP: false
```

Keep `enableEgressIP` disabled for this configuration. The SNAT override is
needed on the OVN DPU service; it is not required on the host installation.
Use a chart and images that support this flag, split IPAM, and
`dpuManifests.ipam.hostInterface.brOVNIPIndex`.

Relevant `DPUServiceTemplate` fields:

```yaml
spec:
  deploymentServiceName: ovn
  helmChart:
    source:
      repoURL: $OVN_KUBERNETES_REPO_URL
      chart: ovn-kubernetes-chart
      version: $OVN_KUBERNETES_CHART_TAG
    values:
      commonManifests:
        enabled: true
      dpuManifests:
        enabled: true
      extendedFeatures:
        disableGatewayRouterSNAT: true
      global:
        enableEgressIP: false
      leaseNamespace: ovn-kubernetes
      gatewayOpts: --gateway-interface=br-dpu
```

## Split IPAM

### Example topology

![Split IPAM topology for worker1 and worker2](images/split-ipam.png)

Worker1 and worker2 each have a paired DPU. The internal
network is `10.0.120.0/24`; the VTEP network is `10.0.130.0/24`.
The diagram's external test addresses are placeholders: use `TMM_EXT_CIDR`
for your external subnet, `TMM_EXT_IP` for the TMM interface/SNAT address,
and `TMM_EXT_GATEWAY_IP` for its HBN next hop.

### Address pools

Create the host pool as a shared subnet with eight addresses reserved per node,
and the VTEP pool as separate `/31` allocations:

```yaml
apiVersion: svc.dpu.nvidia.com/v1alpha1
kind: DPUServiceIPAM
metadata:
  name: host-pool
  namespace: dpf-operator-system
spec:
  ipv4Subnet:
    subnet: "10.0.120.0/24"
    gateway: "10.0.120.1"
    perNodeIPCount: 8
---
apiVersion: svc.dpu.nvidia.com/v1alpha1
kind: DPUServiceIPAM
metadata:
  name: vtep-pool
  namespace: dpf-operator-system
spec:
  ipv4Network:
    network: "10.0.130.0/24"
    gatewayIndex: 0
    prefixSize: 31
```

The host pool uses `poolType: ippool`; the VTEP pool uses
`poolType: cidrpool`. The example allocations are:

| Endpoint | Allocation | DPU1 / worker1 | DPU2 / worker2 |
| --- | --- | --- | --- |
| Shared HBN gateway | Host pool gateway / HBN VRR | `10.0.120.1/24` | `10.0.120.1/24` |
| Host PF and OVN gateway router | Host index `2` | `10.0.120.3/24` | `10.0.120.11/24` |
| Example TMM `tmm_int` | Host index `3` | `10.0.120.4/24` | `10.0.120.12/24` |
| HBN internal SVI, attached through `ovnk_if` | Host index `4` | `10.0.120.5/24` | `10.0.120.13/24` |
| OVN `br-ovn` | Host index `5` | `10.0.120.6/24` | `10.0.120.14/24` |
| HBN `vtep_if` | VTEP gateway index `0` | `10.0.130.0/31` | `10.0.130.2/31` |
| OVN `br-vtep` | VTEP index `1` | `10.0.130.1/31` | `10.0.130.3/31` |

Host indexes are zero based within each node's allocation, starting at `.1`
and `.9` in this example. Eight addresses per node is an allocation group;
all host-facing interfaces use the shared `/24` prefix. Allocation order can
change, so check the assigned addresses before configuring next hops.
The `br-int` labels show logical OVN gateway router addresses.
Host PF addressing is handled by the OVN provisioner from the host pool.

### OVN DPUServiceConfiguration

Configure the pools and separate indexes for the host PF and `br-ovn`:

```yaml
spec:
  deploymentServiceName: ovn
  serviceConfiguration:
    helmChart:
      values:
        dpuManifests:
          hostCIDR: $TARGETCLUSTER_NODE_CIDR
          ipam:
            vtep:
              cidr: 10.0.130.0/24
              pool: vtep-pool
              poolType: cidrpool
              ipIndex: 1
            hostInterface:
              cidr: 10.0.120.0/24
              pool: host-pool
              poolType: ippool
              ipIndex: 2
              brOVNIPIndex: 5
```

Set `hostCIDR` to the host cluster's node network. It is separate from the
host-interface pool and the pod network. Populate the usual API endpoint,
pod/service CIDRs, and host-cluster credentials for your deployment.

### DPUFlavor and DPUServiceInterface

Keep the `br-dpu` ↔ `br-ovn` patch connection and the host representor
`pf0hpf` on `br-dpu`. Add a separate bridge for the VTEP address in the
flavor's OVS script:

```bash
ovs-vsctl --may-exist add-br br-vtep
ovs-vsctl set bridge br-vtep datapath_type=netdev
```

Create the patch service interface that connects `br-vtep` to HBN:

```yaml
apiVersion: svc.dpu.nvidia.com/v1alpha1
kind: DPUServiceInterface
metadata:
  name: vtep
  namespace: dpf-operator-system
spec:
  template:
    spec:
      template:
        metadata:
          labels:
            port: vtep
        spec:
          interfaceType: patch
          patch:
            peerBridge: br-vtep
```

### HBN configuration and service chain

In HBN's `DPUServiceConfiguration`, retain the loopback request and add these
host and VTEP requests to the `k8s.v1.cni.cncf.io/networks` annotation:

```json
[
  {"name": "iprequest", "interface": "ip_ovnk", "cni-args": {"poolNames": ["host-pool"], "poolType": "ippool", "allocateIPWithIndex": 4}},
  {"name": "iprequest", "interface": "ip_vtep", "cni-args": {"poolNames": ["vtep-pool"], "poolType": "cidrpool", "allocateDefaultGateway": true}}
]
```

These are entries in the existing JSON array. Use `ip_ovnk` for the internal
SVI address and configure the shared gateway `10.0.120.1/24`. Add `vtep_if`
to `spec.interfaces` on the HBN network (`mybrhbn` in this example), and use
`{{ ipaddresses.ip_vtep.cidr }}` for its address in `startupYAMLJ2`.
HBN interface names must have the `_if` suffix. Request enough SF resources
in the HBN service template for all configured interfaces.

Add the VTEP connection to `DPUDeployment.spec.serviceChains.switches`:

```yaml
- ports:
    - serviceInterface:
        matchLabels:
          port: vtep
    - service:
        name: hbn
        interface: vtep_if
```

The host-facing chain connects the `br-ovn` patch to HBN `ovnk_if`.
For the illustrative TMM path, `tmm_int` joins that internal network and
`tmm_ext` connects to HBN `tmm_ext_if` on `TMM_EXT_CIDR`.

## Routing and verification

Provide fabric reachability for each DPU's VTEP `/31`, including return routes.
Keep this transport path separate from the internal network's egress route
through TMM. In the shared host subnet example, HBN's VRR gateway provides
the OVN next hop, and HBN routes pod egress toward the TMM internal address.
TMM applies SNAT using `TMM_EXT_IP` and forwards through its external interface.
Provide return routing to the pod networks as well.

```text
pod → OVN gateway router (pod source preserved) → br-dpu → br-ovn
    → HBN → tmm_int → TMM SNAT → tmm_ext → external network
```

Verify that `br-ovn` and the host PF have distinct host-pool addresses,
`br-vtep` uses the separate VTEP pool, and Geneve connectivity works between
DPUs. For egress, confirm that pod traffic reaches `tmm_int` with its original
source, leaves `tmm_ext` with the chosen SNAT address, and receives replies.
