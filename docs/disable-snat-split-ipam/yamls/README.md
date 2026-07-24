# Disable gateway SNAT and split IPAM deployment manifests

These sample manifests configure HBN and OVN-Kubernetes with gateway SNAT
disabled and separate host-interface and VTEP address pools. See
[configuration.md](../configuration.md) for the topology and required settings.
Adapt the addressing, routing, and provisioning values to your deployment.

## Prepare the manifests

DPF, a DPU cluster, the host OVN installation, registry access, and the SR-IOV
device-plugin configuration must be available. Provide fabric routing for the
VTEP network and an egress/return path for the pod networks.

Replace the following placeholders:

| Placeholder | Meaning | Files |
| --- | --- | --- |
| `$BFB_NAME` | BFB resource name; must match the deployment reference | `bfb.yaml`, `dpudeployment.yaml` |
| `$BFB_URL` | BFB download URL | `bfb.yaml` |
| `$WORKLOADS_SRIOV_DP_RESOURCE_NAME` | SR-IOV resource name; `-device-plugin-config` is appended to form the configuration name | `dpudeployment.yaml` |
| `$TARGETCLUSTER_API_SERVER_HOST` | Host cluster API endpoint, using port `6443` | `dpuserviceconfig_ovn.yaml` |
| `$POD_NETWORK` | OVN pod network including per-node mask, e.g. `11.0.0.0/16/24` | `dpuserviceconfig_ovn.yaml` |
| `$SERVICE_CIDR` | Host cluster service network CIDR | `dpuserviceconfig_ovn.yaml` |
| `$TARGETCLUSTER_NODE_CIDR` | Host cluster node network CIDR | `dpuserviceconfig_ovn.yaml` |
| `$OVN_KUBERNETES_REPO_URL` | OVN chart registry URL | `dpuservicetemplate_ovn.yaml` |
| `$OVN_KUBERNETES_CHART_NAME` | OVN chart name | `dpuservicetemplate_ovn.yaml` |
| `$OVN_KUBERNETES_CHART_TAG` | Chart version supporting gateway SNAT control and split IPAM | `dpuservicetemplate_ovn.yaml` |
| `$WORKER1_HOSTNAME` | First worker hostname used in the HBN DPU hostname pattern | `dpuserviceconfig_hbn.yaml` |
| `$WORKER2_HOSTNAME` | Second worker hostname used in the HBN DPU hostname pattern | `dpuserviceconfig_hbn.yaml` |

Check that the HBN hostname patterns match the paired DPU node names. Adjust
BGP AS values, VLANs/VNIs, gateways, and next hops for your network. The example
uses `10.0.120.0/24` for the shared host pool and `10.0.130.0/24` for VTEPs.
Keep the IPAM indexes consistent with the interface allocations described in
[configuration.md](../configuration.md).

Review the BFB, DPU flavor, image versions, and device selectors for your
hardware. The flavor resource is named `linux-cloud-flavor` in
`dpuflavor-hbn-ovnk.yaml`; the deployment must reference the same name.

The `netshoot` manifests provide an illustrative SNAT service with `tmm_int`
and `tmm_ext` interfaces. Use your own service configuration for an F5/TMM
setup and update the service-interface selectors in `dpudeployment.yaml`.
Replace the external test addresses with values for `TMM_EXT_CIDR`,
`TMM_EXT_IP`, and `TMM_EXT_GATEWAY_IP`. These are descriptive placeholders;
the sample scripts contain literal test addresses that must be edited separately.

After exporting the listed variables, render the manifests with an explicit
allowlist so embedded shell scripts retain their runtime variables:

```bash
mkdir -p rendered
for manifest in *.yaml; do
  envsubst '$BFB_NAME $BFB_URL $WORKLOADS_SRIOV_DP_RESOURCE_NAME $TARGETCLUSTER_API_SERVER_HOST $POD_NETWORK $SERVICE_CIDR $TARGETCLUSTER_NODE_CIDR $OVN_KUBERNETES_REPO_URL $OVN_KUBERNETES_CHART_NAME $OVN_KUBERNETES_CHART_TAG $WORKER1_HOSTNAME $WORKER2_HOSTNAME' \
    < "$manifest" > "rendered/$manifest"
done
```

Preserve `{{ ... }}` and `{% ... %}` in HBN's `startupYAMLJ2`; HBN evaluates
them at runtime. Ensure all listed variables are populated before applying.

## Deployment order

Run these commands from the `rendered` directory with the host/management
cluster context, where DPF watches the resources. Use the DPU cluster's
kubeconfig for DPU node and pod checks.

```bash
# BFB and DPU flavor
kubectl apply -f bfb.yaml
kubectl apply -f dpuflavor-hbn-ovnk.yaml

# Loopback, host, and VTEP address pools
kubectl apply -f hbn-loopback-ipam.yaml
kubectl apply -f hbn-ovn-ipam.yaml

# OVN host-cluster credentials
kubectl apply -f ovn-credentials.yaml

# Physical uplinks and OVN/VTEP patch interfaces
kubectl apply -f physical-ifaces.yaml
kubectl apply -f ovn-iface.yaml
kubectl apply -f vtep-iface.yaml

# HBN and OVN templates and configurations
kubectl apply -f dpuservicetemplate_hbn.yaml
kubectl apply -f dpuservicetemplate_ovn.yaml
kubectl apply -f dpuserviceconfig_hbn.yaml
kubectl apply -f dpuserviceconfig_ovn.yaml
```

Deploy your SNAT service and its interfaces before applying the DPUDeployment.
To use the included Netshoot example:

```bash
kubectl apply -f dpuserviceipam_netshoot.yaml
kubectl apply -f dpuservicenad_netshoot.yaml
kubectl apply -f dpuserviceinterface_netshoot.yaml
kubectl apply -f dpuservice_netshoot.yaml
```

The example service is a standalone DPUService connected through the deployment's
service chains. Its external NAD disables IPAM; the external pool is not
attached to that chain.

Once prerequisite resources are available, create the deployment:

```bash
kubectl apply -f dpudeployment.yaml
```

## Post-deployment verification

```bash
# Host/management cluster: DPU provisioning and service status
kubectl wait --for=condition=Ready dpus -A --all --timeout=300s
kubectl -n dpf-operator-system get dpudeployments,dpuservices,dpuserviceipams

# DPU cluster: node readiness and pod status
kubectl --kubeconfig=<dpu-kubeconfig> wait \
  --for=condition=Ready nodes --all --timeout=300s
kubectl --kubeconfig=<dpu-kubeconfig> get pods -A -o wide

# Host cluster: OVN DPU-host pods
kubectl -n ovn-kubernetes wait --for=condition=Ready \
  pods -l app.kubernetes.io/component=ovnkube-node-dpu-host --timeout=300s
```

Confirm that the HBN, OVN, and egress service pods are ready. Check that:

- The host PF and `br-ovn` have distinct addresses from the shared host pool.
- HBN `vtep_if` and OVN `br-vtep` use opposite endpoints of each VTEP `/31`,
  with fabric reachability between DPUs.
- The internal gateway and egress next hops match the allocated addresses.
- Pod egress reaches the SNAT service with its original source IP, leaves
  with the configured external SNAT address, and receives replies.

Use the address table in [configuration.md](../configuration.md) to check the
sample topology; confirm actual allocations for your deployment.
