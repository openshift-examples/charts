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

Prerequisite for the provisioning VM: a Secret with the subscription
credentials, name `provisioning.subscriptionSecret` (default `rh-subscription`),
keys `org` and `activationKey`. The organization ID and the activation key are
shown on the
[Activation Keys](https://console.redhat.com/settings/connector/activation-keys)
page of the Red Hat Hybrid Cloud Console.

```bash
oc create secret generic rh-subscription -n rbohne-vcp1 \
  --from-literal=org=<ORG_ID> --from-literal=activationKey=<ACTIVATION_KEY>
```

The Secret is attached to the VM as a disk. Without it, the VM stays in
`Starting` (virt-launcher pod: `FailedMount ... secret "rh-subscription" not
found`) and starts as soon as the Secret exists.

Install the chart:

```bash
helm repo add openshift-examples https://openshift-examples.github.io/charts/
helm show values openshift-examples/ocp-v-vcp-lab > lab-values.yaml
# Adjust lab-values.yaml: cluster, nodes.list (MAC addresses), networks, ssh keys

helm upgrade --install vcp1 openshift-examples/ocp-v-vcp-lab \
  --namespace rbohne-vcp1 -f lab-values.yaml
```

Password of `cloud-user` (console login only, SSH password login is disabled):
OpenShift console, VirtualMachine `provisioning`, **Guest login credentials**, or

```bash
oc get vm provisioning -n rbohne-vcp1 \
  -o jsonpath='{.spec.template.spec.volumes[?(@.name=="cloudinitdisk")].cloudInitNoCloud.userData}' \
  | grep '^password:'
```

Copy the pull secret to `/home/kni/pull-secret.txt` on the provisioning VM.

## Notes

* Labels on the node VMs: `redfish-enabled: "true"` (matches the `vm_selector`
  of ocp-v-redfish), `vcp-cluster: <cluster>` and `vcp-role: control-plane|worker`.
  A required pod anti-affinity places VMs of the same role on different nodes.
* `runStrategy`: Ironic powers the VMs on and off via Redfish. On upgrade the
  chart keeps the current `runStrategy` of existing VMs (Helm `lookup`). With
  Argo CD, `lookup` does not work, add `ignoreDifferences` for `/spec/runStrategy`.
* `descheduler.preferNoEviction: true` (default) adds the annotation
  `descheduler.alpha.kubernetes.io/prefer-no-eviction: "true"` to the template
  of all VMs. The descheduler of the hosting cluster (for example the profile
  `KubeVirtRelieveAndMigrate`) then does not evict them. The node VMs have
  `evictionStrategy: None`, an eviction would restart them, for example in the
  middle of an installation. On running VMs the annotation takes effect without
  a restart.
* `provisioning.enabled: false` skips the provisioning VM.
* Provisioning VM, cloud-init: the inline userData (shown by the console) contains
  only user, password, hostname, SSH keys and the users. KubeVirt limits inline
  userData to 2048 bytes, so the setup script and the bridge configuration are
  in the ConfigMap `<provisioning.name>-setup`, attached as disk
  `/dev/disk/by-id/virtio-setup` and run once by cloud-init.
* `provisioning.kniSshAuthorizedKeys`: additional SSH public keys for the user
  `kni`, besides `provisioning.sshAuthorizedKey`.
* Password: `provisioning.password`, otherwise the password of the existing VM
  (Helm `lookup`), otherwise a random one (`xxxx-xxxx-xxxx`). `lookup` returns
  nothing with `helm template`, `--dry-run` or Argo CD: there the password
  changes on every render, set `provisioning.password` or ignore the
  difference.
* Subscription: the Secret disk is an ISO with one file per key
  (`/dev/disk/by-id/virtio-rhsubscription`). The setup script mounts it, runs
  `subscription-manager register` and unmounts it. The credentials are neither
  in the Helm values nor in the VM spec. Anyone who can read Secrets in the
  namespace or log in to the VM as root can read them.
* cloud-init disables all repositories and enables only
  `rhel-10-for-x86_64-baseos-rpms` and `rhel-10-for-x86_64-appstream-rpms`.
  An activation key can enable additional repositories, and a single broken
  one (e.g. a 404 source repository) breaks every dnf command.
* Run `sudo subscription-manager unregister` on the provisioning VM before you
  delete it, to avoid stale systems in the subscription inventory.
