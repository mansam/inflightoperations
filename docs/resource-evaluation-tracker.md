# Resource Evaluation Tracker — OpenShift Core Cluster Operator Resources

Systematic evaluation of resources managed by OpenShift core cluster operators
to determine which have operational signals worth surfacing as InFlightOperations.

Resources that already have rulesets (ClusterOperator, ClusterVersion, Machine,
MachineSet, MachineConfigPool, CSV, InstallPlan, Subscription, Deployment, PVC)
are excluded — those are considered done.

## Evaluation Criteria

A resource is **approved** for a ruleset if it passes criteria 1, 2, and at least one of 3a/3b:

1. **Actionable status signals exist** — `.status.phase`, `.status.conditions[]`, or numeric spec/status divergence
2. **Signals are temporal** — the condition starts and ends (not permanent)
3. **(a) Unique signal** not already captured by an existing ruleset, OR **(b) Finer-grained context** the existing ruleset can't provide

## Summary

| ID  | Group | Resource                     | API Group                              | Decision    | Notes                                                  |
|-----|-------|------------------------------|----------------------------------------|-------------|--------------------------------------------------------|
| A1  | A     | Authentication               | operator.openshift.io                  | rejected    | Redundant with ClusterOperator                         |
| A2  | A     | CloudCredential              | operator.openshift.io                  | rejected    | Redundant with ClusterOperator                         |
| A3  | A     | Console                      | operator.openshift.io                  | rejected    | Redundant with ClusterOperator                         |
| A4  | A     | Config (imageregistry)       | imageregistry.operator.openshift.io    | rejected    | StorageMigrated doesn't exist; unique conditions too granular |
| A5  | A     | DNS                          | operator.openshift.io                  | rejected    | Redundant with ClusterOperator                         |
| A6  | A     | Etcd                         | operator.openshift.io                  | approved    | Per-node static pod rollout visibility                 |
| A7  | A     | IngressController            | operator.openshift.io                  | approved    | LB/DNS provisioning, canary health                     |
| A8  | A     | InsightsOperator             | operator.openshift.io                  | rejected    | Redundant with ClusterOperator                         |
| A9  | A     | KubeAPIServer                | operator.openshift.io                  | approved    | Per-node static pod rollout visibility                 |
| A10 | A     | KubeControllerManager        | operator.openshift.io                  | approved    | Per-node static pod rollout visibility                 |
| A11 | A     | KubeScheduler                | operator.openshift.io                  | approved    | Per-node static pod rollout visibility                 |
| A12 | A     | KubeStorageVersionMigrator   | operator.openshift.io                  | rejected    | Redundant with ClusterOperator                         |
| A13 | A     | Network                      | operator.openshift.io                  | rejected    | Standard conditions only; migration conditions never implemented |
| A14 | A     | OpenShiftAPIServer           | operator.openshift.io                  | approved    | Per-node static pod rollout visibility (static pod op) |
| A15 | A     | OpenShiftControllerManager   | operator.openshift.io                  | rejected    | Redundant with ClusterOperator                         |
| A16 | A     | ServiceCA                    | operator.openshift.io                  | rejected    | Redundant with ClusterOperator                         |
| A17 | A     | Storage                      | operator.openshift.io                  | rejected    | Redundant with ClusterOperator                         |
| B1  | B     | BareMetalHost                | metal3.io                              | approved    | Rich provisioning state machine                        |
| B2  | B     | CatalogSource                | operators.coreos.com                   | rejected    | Degraded state signal, not an operation; no conditions populated |
| C1  | C     | KubeletConfig                | machineconfiguration.openshift.io      | rejected    | Redundant with MachineConfigPool                       |
| C2  | C     | ContainerRuntimeConfig       | machineconfiguration.openshift.io      | rejected    | Redundant with MachineConfigPool                       |
| C3  | C     | CredentialsRequest           | cloudcredential.openshift.io           | rejected    | Provisioning is near-instantaneous; conditions are error states |
| C4  | C     | PerformanceProfile           | performance.openshift.io               | rejected    | Standard conditions only; redundant with ClusterOperator |
| D1  | D     | Build                        | build.openshift.io                     | approved    | Clear phase lifecycle (Pending, Running)               |
| D2  | D     | StorageVersionMigration      | migration.k8s.io                       | approved    | Running condition for in-progress migrations           |
| D3  | D     | CertificateSigningRequest    | certificates.k8s.io                    | rejected    | Lifecycle under 10 seconds; too noisy for IFO          |
| E1  | E     | MachineConfig                | machineconfiguration.openshift.io      | rejected    | No status; rolls up to MachineConfigPool               |
| E2  | E     | StorageClass                 | storage.k8s.io                         | rejected    | No status subresource                                  |
| E3  | E     | ServiceMonitor et al.        | monitoring.coreos.com                  | rejected    | No status; pure config consumed by Prometheus          |
| E4  | E     | ConsoleLink et al.           | console.openshift.io                   | rejected    | No status; pure UI metadata                            |
| E5  | E     | OAuth / OAuthClient          | oauth.openshift.io                     | rejected    | No operational status                                  |
| E6  | E     | ImageContentSourcePolicy     | operator.openshift.io                  | rejected    | No status subresource                                  |
| E7  | E     | Tuned                        | tuned.openshift.io                     | rejected    | No status on individual profiles                       |
| E8  | E     | Proxy / Infrastructure       | config.openshift.io                    | rejected    | Informational, not operational                         |
| E9  | E     | MachineHealthCheck           | machine.openshift.io                   | approved    | currentHealthy < expectedMachines = remediation        |

**Totals:** 10 approved, 25 rejected

---

## Group A: operator.openshift.io Config Resources

### Batch Analysis

All 17 resources have standard Available/Progressing/Degraded/Upgradeable conditions.
The existing `clusteroperator-rules` ruleset already watches ClusterOperator objects and
detects operations from these same condition combinations. Resources with ONLY standard
conditions are **rejected as redundant**.

Resources with additional unique conditions are evaluated individually below.

### A6, A9, A10, A11, A14: Static Pod Operators — APPROVED

**Resources:** Etcd, KubeAPIServer, KubeControllerManager, KubeScheduler, OpenShiftAPIServer

These operators manage static pods on control plane nodes. Beyond the standard conditions,
they report:

- `NodeInstallerProgressing` — True when the installer is rolling out new static pod
  revisions across nodes. The ClusterOperator shows "Progressing" but cannot tell you
  that the bottleneck is static pod rollout on a specific node.
- `InstallerControllerDegraded` — True when the installer controller itself has errors,
  distinct from general operator degradation.
- `StaticPodsDegraded` — True when static pods on one or more nodes are unhealthy.

**Why this adds value:** During a cluster upgrade, the ClusterOperator for kube-apiserver
might show "Progressing" for 30+ minutes. The operator config resource tells you it's
because NodeInstallerProgressing=True — static pods are being rolled out node by node.
This is not visible from the ClusterOperator.

**Operations detected:**
| Operation | Condition | Meaning |
|-----------|-----------|---------|
| NodeRollout | NodeInstallerProgressing=True | Static pods rolling out across nodes |
| InstallerControllerDegraded | InstallerControllerDegraded=True | Installer controller errors |
| StaticPodsDegraded | StaticPodsDegraded=True | Static pods unhealthy on some nodes |

**Correlation:** `cluster-update` group, `child` role (siblings of ClusterOperator IFOs).

**Rulesets:** `rules/openshift/etcd_operationrule.yaml`, `kubeapiserver_operationrule.yaml`,
`kubecontrollermanager_operationrule.yaml`, `kubescheduler_operationrule.yaml`,
`openshiftapiserver_operationrule.yaml`

### A7: IngressController — APPROVED

**Resource:** IngressController (operator.openshift.io/v1)

Beyond standard conditions, IngressController reports:
- `LoadBalancerManaged` / `LoadBalancerReady` — whether a cloud load balancer is managed
  and whether it has been successfully provisioned
- `DNSManaged` / `DNSReady` — whether DNS records are managed and ready
- `CanaryChecksSucceeding` — health of canary route checks

**Why this adds value:** When an IngressController is created or reconfigured, the
ClusterOperator for ingress shows "Progressing." But the operator config tells you
specifically that the load balancer is still provisioning, or that DNS records haven't
propagated yet. These are distinct, user-actionable signals.

**Operations detected:**
| Operation | Condition | Meaning |
|-----------|-----------|---------|
| LoadBalancerProvisioning | LoadBalancerManaged=True AND LoadBalancerReady=False | LB being provisioned |
| DNSProvisioning | DNSManaged=True AND DNSReady=False | DNS records propagating |
| CanaryFailing | CanaryChecksSucceeding=False | Canary route health checks failing |

**Correlation:** `cluster-update` group, `child` role.

**Ruleset:** `rules/openshift/ingresscontroller_operationrule.yaml`

### A1-A3, A5, A8, A12, A15-A17: Standard-Only — REJECTED

Authentication, CloudCredential, Console, DNS, InsightsOperator, KubeStorageVersionMigrator,
OpenShiftControllerManager, ServiceCA, Storage — all have only standard
Available/Progressing/Degraded/Upgradeable conditions. Fully redundant with ClusterOperator.

### A4: Config (imageregistry) — REJECTED

Investigated the `imageregistry.operator.openshift.io/v1` source code. `StorageMigrated`
does not exist — it was a false hypothesis. The actual unique conditions are:
`Removed`, `NodeCADaemonProgressing`, `NodeCADaemonAvailable`,
`NodeCADaemonControllerDegraded`, `ImageConfigControllerDegraded`,
`ImageRegistryCertificatesControllerDegraded`, and various `Storage*` conditions
(StorageExists, StorageTagged, StorageEncrypted — one-time verification, not temporal).
`ImagePrunerDegraded` lives on the ClusterOperator, not on Config.

Rejected: unique conditions are sub-component detail too granular for IFO. Standard
conditions are redundant with ClusterOperator.

### A13: Network — REJECTED

Investigated the `openshift/cluster-network-operator` source code. The
`Network.operator.openshift.io/v1` resource has ONLY the standard 4 conditions.
Network type migration conditions (`NetworkTypeMigrationInProgress`, etc.) were
proposed in an enhancement but network type migration is now deprecated and the
conditions were never implemented. The only non-standard condition in the network
ecosystem (`NetworkDiagnosticsAvailable`) lives on `Network.config.openshift.io`,
a different resource, and is a health indicator, not an operation signal.

Rejected: standard conditions only, fully redundant with ClusterOperator.

---

## Group B: Phase/State Resources

### B1: BareMetalHost — APPROVED

**Resource:** BareMetalHost (metal3.io/v1alpha1)

BareMetalHost has a `.status.provisioning.state` field with a rich lifecycle:
inspecting, preparing, provisioning, provisioned, deprovisioning, deleting, error,
available, externally provisioned, unmanaged, match profile, registering.

**Why this adds value:** BareMetalHost provisioning is a long-running, user-visible
operation on bare-metal clusters. No existing ruleset covers this. Machine rulesets
track the Machine resource, but BareMetalHost provides the lower-level hardware
provisioning detail.

**Operations detected:**
| Operation | Expression | Meaning |
|-----------|-----------|---------|
| Inspecting | provisioning.state == "inspecting" | Hardware inspection |
| Preparing | provisioning.state == "preparing" | Pre-provisioning preparation |
| Provisioning | provisioning.state == "provisioning" | OS provisioning |
| Deprovisioning | provisioning.state == "deprovisioning" | Being deprovisioned |

**Note:** Only available on bare-metal clusters. The target GVR will not exist on
cloud-provisioned clusters (ruleset will report InvalidTarget, which is fine).

**Ruleset:** `rules/openshift/baremetalhost_operationrule.yaml`

### B2: CatalogSource — REJECTED

Investigated the OLM source code. `.status.conditions[]` exists in the struct but
is **never populated** by the controller. Status is communicated via legacy
`.status.reason`/`.status.message` fields and `.status.connectionState.lastObservedState`
(gRPC connectivity: READY, CONNECTING, TRANSIENT_FAILURE, IDLE, SHUTDOWN).

CONNECTING/TRANSIENT_FAILURE states are long-lived degraded states (gRPC retries with
exponential backoff indefinitely), not temporal operations. They represent "something
is broken" rather than "something is happening."

Rejected: degraded state signal, not an operation. No conditions populated.

---

## Group C: Applied/Provisioned Conditions

### C1, C2: KubeletConfig / ContainerRuntimeConfig — REJECTED

These resources have Success/Failure conditions, but they indicate whether the config
has been **rendered into a MachineConfig**. The actual rollout is tracked by the
MachineConfigPool ruleset (Updating, UpdatingDegraded). Tracking rendering separately
would add noise without actionable value.

### C3: CredentialsRequest — REJECTED

Investigated the `openshift/cloud-credential-operator` source code. Provisioning is
synchronous and near-instantaneous — the reconciler calls the cloud actuator's
`Create()`/`Update()` synchronously and sets `provisioned=true` in the same reconcile
loop. Typical time: seconds.

Condition types are all error/failure states: `InsufficientCloudCreds`,
`MissingTargetNamespace`, `CredentialsProvisionFailure`, `CredentialsDeprovisionFailure`,
`Ignored`, `StaleCredentials`, `OrphanedCloudResource`.

Rejected: provisioning too fast for IFO; conditions are error states, not operations.

### C4: PerformanceProfile — REJECTED

Investigated the `openshift/cluster-node-tuning-operator` source code. PerformanceProfile
has ONLY the standard 4 conditions (Available, Progressing, Degraded, Upgradeable). No
domain-specific condition types. Domain-specific info is encoded in Reason/Message fields
of Degraded (e.g., `ConditionReasonMCPDegraded`, `ConditionKubeletFailed`), but these are
reason strings, not separate condition types.

Rejected: standard conditions only, redundant with ClusterOperator for node-tuning.

---

## Group D: Ongoing Action Resources

### D1: Build — APPROVED

**Resource:** Build (build.openshift.io/v1), namespaced

Build has a `.status.phase` field with values: New, Pending, Running, Complete, Failed,
Error, Cancelled. The in-progress phases (Pending, Running) are clear operational signals.

**Why this adds value:** Builds are user-initiated, long-running processes with clear
start/end semantics. No existing ruleset covers them. They are one of the few core
OpenShift resources that genuinely represent an ongoing action.

**Operations detected:**
| Operation | Expression | Meaning |
|-----------|-----------|---------|
| Pending | phase == "Pending" | Build queued, waiting for resources |
| Running | phase == "Running" | Build actively executing |

**Ruleset:** `rules/openshift/build_operationrule.yaml`

### D2: StorageVersionMigration — APPROVED

**Resource:** StorageVersionMigration (migration.k8s.io/v1alpha1), cluster-scoped

StorageVersionMigration has conditions: Running, Succeeded, Failed. When a migration
is in progress, Running=True.

**Why this adds value:** Storage version migrations happen during cluster upgrades
and can take significant time. No existing ruleset covers them. They are directly
related to the cluster update process.

**Operations detected:**
| Operation | Expression | Meaning |
|-----------|-----------|---------|
| Migrating | Running=True | Migration in progress |

**Correlation:** `cluster-update` group, `child` role.

**Note:** This API may be at v1alpha1 or v1. The GVR should be verified on a live
cluster. The resource may not exist on all cluster versions.

**Ruleset:** `rules/openshift/storageversionmigration_operationrule.yaml`

### D3: CertificateSigningRequest — INVESTIGATE

CSR (certificates.k8s.io/v1) represents an approval workflow. Pending CSRs are awaiting
approval. However, the machine-approver auto-approves most CSRs within seconds.

**TODO:** Evaluate whether the lifecycle is long enough to warrant a watch. On most
clusters, CSRs are approved almost instantly, so the IFO would be created and completed
within a single evaluation cycle. May only be valuable for clusters with manual CSR
approval policies.

---

## Group E: No Operational Status

### E1-E8: REJECTED

| ID | Resource(s) | Reason |
|----|-------------|--------|
| E1 | MachineConfig | No status subresource; operational impact tracked via MachineConfigPool |
| E2 | StorageClass | No status subresource; pure declarative config |
| E3 | ServiceMonitor, PodMonitor, PrometheusRule | No status; consumed by Prometheus operator |
| E4 | ConsoleLink, ConsoleNotification, ConsolePlugin | No status; pure UI metadata |
| E5 | OAuth, OAuthClient | No operational status; static auth config |
| E6 | ImageContentSourcePolicy, ImageDigestMirrorSet | No status subresource |
| E7 | Tuned | No status on individual profile objects |
| E8 | Proxy, Infrastructure | Informational config, not operational |

### E9: MachineHealthCheck — APPROVED

**Resource:** MachineHealthCheck (machine.openshift.io/v1beta1), namespaced

MachineHealthCheck has `.status.currentHealthy` and `.status.expectedMachines`. When
currentHealthy < expectedMachines, the health check has identified unhealthy machines
and remediation (machine deletion + recreation) is underway or pending.

**Why this adds value:** Machine remediation is a significant cluster operation —
unhealthy nodes are being replaced. The existing Machine ruleset tracks individual
Machine provisioning/deletion, but MachineHealthCheck tells you WHY machines are
being replaced (health check triggered remediation). This is a distinct signal.

**Operations detected:**
| Operation | Expression | Meaning |
|-----------|-----------|---------|
| Remediating | currentHealthy < expectedMachines | Unhealthy machines detected, remediation in progress |

**Ruleset:** `rules/openshift/machinehealthcheck_operationrule.yaml`
