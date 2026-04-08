# OpenShift Platform Rulesets

OperationRuleSet definitions for OpenShift platform resources beyond the core
set in `rules/`. These rulesets target operator-level config resources and
platform primitives that provide operational visibility not available from
the higher-level ClusterOperator ruleset.

## Rulesets

### Static Pod Operators

Five rulesets covering the static pod operators that manage control plane
components. These detect per-node static pod rollout progress and installer
health, which is not visible from the ClusterOperator resource.

| File | Target Resource | Operations |
|------|----------------|------------|
| `etcd_operationrule.yaml` | etcds.operator.openshift.io/v1 | NodeRollout, InstallerControllerDegraded, StaticPodsDegraded |
| `kubeapiserver_operationrule.yaml` | kubeapiservers.operator.openshift.io/v1 | NodeRollout, InstallerControllerDegraded, StaticPodsDegraded |
| `kubecontrollermanager_operationrule.yaml` | kubecontrollermanagers.operator.openshift.io/v1 | NodeRollout, InstallerControllerDegraded, StaticPodsDegraded |
| `kubescheduler_operationrule.yaml` | kubeschedulers.operator.openshift.io/v1 | NodeRollout, InstallerControllerDegraded, StaticPodsDegraded |
| `openshiftapiserver_operationrule.yaml` | openshiftapiservers.operator.openshift.io/v1 | NodeRollout, InstallerControllerDegraded, StaticPodsDegraded |

**Operations:**

- **NodeRollout** — `NodeInstallerProgressing=True`. The installer is rolling
  out new static pod revisions across control plane nodes. During a cluster
  upgrade, this is often the bottleneck — the ClusterOperator shows
  "Progressing" but this tells you that nodes are being updated one by one.

- **InstallerControllerDegraded** — `InstallerControllerDegraded=True`. The
  installer controller itself has errors preventing it from rolling out new
  revisions.

- **StaticPodsDegraded** — `StaticPodsDegraded=True`. Static pods on one or
  more control plane nodes are unhealthy.

### IngressController

| File | Target Resource | Operations |
|------|----------------|------------|
| `ingresscontroller_operationrule.yaml` | ingresscontrollers.operator.openshift.io/v1 | LoadBalancerProvisioning, DNSProvisioning, CanaryFailing |

**Operations:**

- **LoadBalancerProvisioning** — `LoadBalancerManaged=True` AND
  `LoadBalancerReady=False`. A cloud load balancer is being provisioned or
  has failed to provision for this IngressController.

- **DNSProvisioning** — `DNSManaged=True` AND `DNSReady=False`. DNS records
  for this IngressController are being created or have failed to propagate.

- **CanaryFailing** — `CanaryChecksSucceeding=False`. The canary route health
  checks are failing, indicating potential ingress routing issues.

### Build

| File | Target Resource | Operations |
|------|----------------|------------|
| `build_operationrule.yaml` | builds.build.openshift.io/v1 | Pending, Running |

**Operations:**

- **Pending** — `phase == "Pending"`. The build is queued and waiting for
  resources (builder pod scheduling, quota, etc.).

- **Running** — `phase == "Running"`. The build is actively executing
  (source checkout, compilation, image push, etc.).

### StorageVersionMigration

| File | Target Resource | Operations |
|------|----------------|------------|
| `storageversionmigration_operationrule.yaml` | storageversionmigrations.migration.k8s.io/v1alpha1 | Migrating |

**Operations:**

- **Migrating** — `Running=True` condition. A storage version migration is
  in progress, re-writing stored API objects from an old storage version to
  the current one. These run during cluster upgrades.

### BareMetalHost

| File | Target Resource | Operations |
|------|----------------|------------|
| `baremetalhost_operationrule.yaml` | baremetalhosts.metal3.io/v1alpha1 | Inspecting, Preparing, Provisioning, Deprovisioning |

**Operations:**

- **Inspecting** — `provisioning.state == "inspecting"`. Hardware inspection
  is in progress (BIOS/firmware inventory, disk detection, NIC detection).

- **Preparing** — `provisioning.state == "preparing"`. Pre-provisioning
  preparation (RAID configuration, firmware updates, cleaning).

- **Provisioning** — `provisioning.state == "provisioning"`. The operating
  system is being written to disk and the host is being configured.

- **Deprovisioning** — `provisioning.state == "deprovisioning"`. The host
  is being cleaned and returned to the available pool.

**Note:** This ruleset only applies to bare-metal clusters. On cloud-provisioned
clusters, the BareMetalHost CRD will not exist, and the ruleset will report
an InvalidTarget condition (which is expected and harmless).

### MachineHealthCheck

| File | Target Resource | Operations |
|------|----------------|------------|
| `machinehealthcheck_operationrule.yaml` | machinehealthchecks.machine.openshift.io/v1beta1 | Remediating |

**Operations:**

- **Remediating** — `currentHealthy < expectedMachines`. The health check
  has identified unhealthy machines and remediation is underway. Unhealthy
  machines are deleted and new ones are created by the MachineSet controller.
  This complements the Machine ruleset which tracks individual machine
  provisioning/deletion.

## Correlation Labels

Rulesets for resources involved in the cluster update process use
correlation labels to group their IFOs with the existing cluster-update
hierarchy:

```yaml
labels:
  ifo.kubevirt.io/correlation-group: cluster-update
  ifo.kubevirt.io/correlation-role: child
```

This links them to the ClusterVersion (root) and ClusterOperator (child)
IFOs in tree views. The static pod operator, IngressController, and
StorageVersionMigration rulesets use these labels.

## Evaluation

All 35 OpenShift core cluster operator resources were evaluated. See
`docs/resource-evaluation-tracker.md` for the complete evaluation with
rationale for each approval and rejection. Final tally: 10 approved
(represented by the rulesets in this directory), 25 rejected.
