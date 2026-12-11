# TODO

## Azure CNI: set the cluster pod CIDR to `10.0.0.0/15`

Implemented and checked locally on 2026-12-11, then discarded to investigate later.
This is optional: CAPZ's own Azure CNI test template (`templates/test/ci/cluster-template-prow-azure-cni-v1.yaml`) keeps `192.168.0.0/16` and works.

### Why

- The Azure CNI template inherits the Cluster pod CIDR `192.168.0.0/16` from `capz/templates/windows-base.yaml`.
- With Azure CNI, pod IPs come from the CAPZ default subnets instead: control plane `10.0.0.0/16`, nodes `10.1.0.0/16`.
- kubeadm copies the pod CIDR into the Linux kube-proxy `clusterCIDR` (ConfigMap `kube-system/kube-proxy`).
  Pod IPs outside it look non-local, so kube-proxy masquerades their traffic to Services to the node IP.
  This only affects pods on the Linux control plane, such as CoreDNS and metrics-server.
  The Windows kube-proxy (`capz/templates/azure-cni/kube-proxy.yaml`) does not use the cluster CIDR.
- `10.0.0.0/15` covers both subnets. `10.0.0.0/8` (the whole VNet) would overlap the `10.96.0.0/12` Service CIDR.

### Change

1. Add `capz/templates/networking/azure-cni/patches/cluster.yaml`:

   ```yaml
   apiVersion: cluster.x-k8s.io/v1beta1
   kind: Cluster
   metadata:
     name: ${CLUSTER_NAME}
     namespace: default
   spec:
     clusterNetwork:
       pods:
         # Azure CNI pod IPs come from the CAPZ default control-plane (10.0.0.0/16)
         # and node (10.1.0.0/16) subnets. kubeadm copies this to the Linux
         # kube-proxy clusterCIDR, so pod-to-Service traffic is not masqueraded.
         # Not 10.0.0.0/8: that would overlap the 10.96.0.0/12 Service CIDR.
         cidrBlocks:
         - 10.0.0.0/15
   ```

2. Add `- path: patches/cluster.yaml` to `patches:` in `capz/templates/networking/azure-cni/kustomization.yaml`.
3. Run `make generate-templates` from `capz/`.
   Expected diff: one line in `capz/templates/windows-azure-cni-ci.yaml` (`192.168.0.0/16` → `10.0.0.0/15`).
4. Add this bullet to the "Azure CNI support" section of `capz/readme.md`, after the `MAX_PODS` bullet:

   ```markdown
   - The cluster pod CIDR is `10.0.0.0/15`, which covers the default control-plane (`10.0.0.0/16`) and node (`10.1.0.0/16`) subnets that pod IPs come from. kubeadm uses it as the Linux kube-proxy `clusterCIDR`, so kube-proxy does not masquerade traffic from pods to Services.
   ```

No kube-proxy restart is needed: the value is in place before `kubeadm init`.

### Already checked

- Only `windows-azure-cni-ci.yaml` changes; the Calico templates are unaffected.
- `clusterctl generate yaml` renders `10.0.0.0/15`, and `kubeadm config validate` accepts it as `podSubnet`.
- Nothing else uses the value:
  - `apply_cloud_provider_azure` passes no `clusterCIDR` to the cloud-provider-azure chart.
  - CAPZ doesn't read the pod CIDR for self-managed clusters.
  - kube-controller-manager ignores it (`allocate-node-cidrs: "false"`).

### To investigate

- Whether to diverge from CAPZ's Azure CNI template, which keeps `192.168.0.0/16`.
- On a real cluster, confirm:
  - the `kube-proxy` ConfigMap shows `clusterCIDR: 10.0.0.0/15`;
  - the `[sig-network]` tests still pass. Node IPs also fall inside the range, so kube-proxy treats host traffic as local too, the same as aks-engine's Azure CNI setup.
- The value assumes CAPZ's default subnets. Update it if the template ever sets custom subnet CIDRs.
- Related but independent: the cloud-provider-azure chart defaults are `allocateNodeCidrs: "true"`, `configureCloudRoutes: "true"` and `clusterCIDR: 10.244.0.0/16`.
  Its values comment says cloud routes should be off for Azure CNI.
  Consider `--set cloudControllerManager.configureCloudRoutes=false` when `NETWORK_PLUGIN=azure-cni`.
