# ocp-v-vcp-lab

VMs for the [virtualized control plane lab](https://examples.openshift.pub/cluster-installation/virtualized-control-plane/):

* Control plane and worker VMs (`nodes.list`), powered off (`runStrategy: Halted`)
  and managed by the installer via Redfish, see the chart `ocp-v-redfish`.
* PodDisruptionBudget for the control plane VMs.
* Optional provisioning VM (installer host for bare metal IPI) with RHEL 10,
  libvirt and the Linux bridge `baremetal`, configured via cloud-init.

## Install

The namespace needs the network attachment definitions `nodes.network` and
`provisioning.network`.

```bash
helm repo add openshift-examples https://openshift-examples.github.io/charts/
helm show values openshift-examples/ocp-v-vcp-lab > lab-values.yaml
# Adjust lab-values.yaml: cluster, nodes.list (MAC addresses), networks, ssh key

helm upgrade --install vcp1 openshift-examples/ocp-v-vcp-lab \
  --namespace rbohne-vcp1 -f lab-values.yaml \
  --set provisioning.subscription.org=<ORG_ID> \
  --set provisioning.subscription.activationKey=<ACTIVATION_KEY>
```

Copy the pull secret to `/home/kni/pull-secret.txt` on the provisioning VM.

## Notes

* Labels on the node VMs: `redfish-enabled: "true"` (matches the `vm_selector`
  of ocp-v-redfish), `vcp-cluster: <cluster>` and `vcp-role: control-plane|worker`.
  A required pod anti-affinity places VMs of the same role on different nodes.
* `runStrategy`: Ironic powers the VMs on and off via Redfish. On upgrade the
  chart keeps the current `runStrategy` of existing VMs (Helm `lookup`). With
  Argo CD, `lookup` does not work, add `ignoreDifferences` for `/spec/runStrategy`.
* `provisioning.enabled: false` skips the provisioning VM.
