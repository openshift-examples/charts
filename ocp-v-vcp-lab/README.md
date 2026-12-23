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

Store the subscription credentials of the provisioning VM in a Secret, not in
the values file. The organization ID and the activation key are shown on the
[Activation Keys](https://console.redhat.com/settings/connector/activation-keys)
page of the Red Hat Hybrid Cloud Console.

```bash
oc create secret generic rh-subscription -n rbohne-vcp1 \
  --from-literal=org=<ORG_ID> --from-literal=activationKey=<ACTIVATION_KEY>
```

Install the chart and read the credentials from the Secret:

```bash
helm repo add openshift-examples https://openshift-examples.github.io/charts/
helm show values openshift-examples/ocp-v-vcp-lab > lab-values.yaml
# Adjust lab-values.yaml: cluster, nodes.list (MAC addresses), networks, ssh key

ORG=$(oc get secret rh-subscription -n rbohne-vcp1 -o jsonpath='{.data.org}' | base64 -d)
KEY=$(oc get secret rh-subscription -n rbohne-vcp1 -o jsonpath='{.data.activationKey}' | base64 -d)
helm upgrade --install vcp1 openshift-examples/ocp-v-vcp-lab \
  --namespace rbohne-vcp1 -f lab-values.yaml \
  --set-string provisioning.subscription.org="$ORG" \
  --set-string provisioning.subscription.activationKey="$KEY"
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
* Subscription: always pass both `--set-string` flags, also on upgrades.
  Without them the cloud-init Secret gets an empty org and activation key
  (only relevant for a new provisioning VM, cloud-init runs once per instance).
* cloud-init disables all repositories and enables only
  `rhel-10-for-x86_64-baseos-rpms` and `rhel-10-for-x86_64-appstream-rpms`.
  An activation key can enable additional repositories, and a single broken
  one (e.g. a 404 source repository) breaks every dnf command.
* The org and activation key are readable by anyone who can read Secrets in
  the namespace: Helm stores the values in the release Secret
  `sh.helm.release.v1.<release>.v<revision>`, and the cloud-init Secret
  `<provisioning.name>-cloud-init` contains them too.
* Run `sudo subscription-manager unregister` on the provisioning VM before you
  delete it, to avoid stale systems in the subscription inventory.
