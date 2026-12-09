# Adversarial Due Diligence Review — koku-service-operator PR #259

## Version & Date

Version: 1.1 | Date: 2026-12-09 | Reviewer: AI-assisted

v1.1: Maintainer decision recorded. Existing installs are re-installed, not
upgraded in place. F1–F4 are accepted, with a release note required. See
[v1.1 Update](#v11-update--re-install-policy).

Scope: [project-koku/koku-service-operator#259](https://github.com/project-koku/koku-service-operator/pull/259)
"Remove operator-managed database/cache, ROS/Kruize, and the Django insights-rbac backend"
(+1,715 / −20,964 across 250+ files; head `18c71e9`, merge base `705efd7`).

## Executive Summary

The PR removes three feature areas from the operator: the dev-only bundled
PostgreSQL/Valkey, ROS and Kruize, and the Django `insights-rbac` backend. After
the PR, rbac-mini, which ships inside the operator image, is the only RBAC
implementation. The PR compiles, passes `go vet`, and passes the unit and envtest
suites. Coverage on the touched packages stays high: `internal/controller` 88.8%
and `internal/resources` 96.4%. The PR also reduces the attack surface and the
operator's privileges substantially. The operator no longer needs cluster-wide
verbs on ClusterRoles, ClusterRoleBindings or StorageClasses, or on StatefulSets
and PVCs, and the Python Keycloak sync script and the Django/Celery RBAC stack are
gone.

The main risk is on the **upgrade path**, not in the new code. The PR's body lists
most of these items as follow-ups, but merging the PR ships the behavior before
those follow-ups exist. The most serious problem is the RBAC backend switch.
Before this PR the default backend was Django: an empty `spec.rbac.backend`
selected Django. So every existing install, beta installs included, moves to
rbac-mini on its next reconcile. That happens without a gate and without an
acknowledgement step, and the `Pinned` image policy does not prevent it. Custom
Django groups, policies and roles are not migrated. The legacy tables remain, but
rbac-mini does not read them. Users who had access only through those custom
grants lose it without any status condition reporting the change.

Secondary risks are stranded resources from removed features. Instances that used
`database.deploy` or `cache.deploy` get stuck Degraded with a misleading message.
Instances that had ROS enabled keep orphaned ROS/Kruize workloads running. The
Kruize ClusterRoleBinding, which grants cluster-wide read on configmaps, pods and
nodes, can no longer be removed by the operator. The remaining findings are
hygiene items.

## Scorecard

| Dimension | Rating | Key gap |
|-----------|--------|---------|
| Security | ★★★★☆ | Least-privilege improvements, but legacy Kruize cluster RBAC is left behind with no automated cleanup (F4) |
| Correctness | ★★★☆☆ | Ungated Django→rbac-mini swap loses authorization data (F1); `deploy: true` CRs get stuck (F2) |
| Auditability | ★★★☆☆ | No condition or Event reports the RBAC backend change or the stranded legacy resources |
| Operational robustness | ★★★☆☆ | Orphaned ROS workloads (F3); a DELETE sweep on every reconcile (F7) |
| Performance | ★★★★★ | Net reduction in workloads and API calls, apart from F7 |
| Design quality | ★★★★☆ | Clean removal; pipeline renumbered consistently; `dependencyProbe` seam is testable |
| Maintainability | ★★★★☆ | About 19k lines of code and tests removed; some stale references remain (F10) |
| Governance | ★★★☆☆ | Unrelated rbac-mini and UBI pin bumps are bundled in (F5); dead upgrade edge (F6); breaking CRD change has no ADR or release note |

## Findings Status Summary

| # | Title | Severity | Status |
|---|-------|----------|--------|
| F1 | Silent Django RBAC → rbac-mini swap discards custom authorization data on upgrade | High → Low | Accepted (re-install policy); release note required |
| F2 | CRs using bundled DB/cache get stuck Degraded with a misleading `:5432` probe error; bundled pods keep running unmanaged | Medium → Low | Accepted (re-install policy); release note required |
| F3 | ROS/Kruize namespaced workloads, CronJobs and NetworkPolicies are orphaned on upgrade | Low | Accepted (re-install policy) |
| F4 | Kruize ClusterRole/ClusterRoleBinding (cluster-wide read) can no longer be removed by the operator | Medium → Low | Accepted; manual cleanup must be in the release note |
| F5 | Unrelated behavior-changing bumps (rbac-mini pin, UBI base) are bundled into a removal PR | Low | Open |
| F6 | `compatible-from.json` declares upgrade edges that contradict the re-install policy | Low | Open (scope widened in v1.1) |
| F7 | `deleteLegacyRBACResources` sends 4 unconditional DELETEs per reconcile and deletes by name without an ownership check | Low | Open (v1.1: remove the sweep) |
| F8 | ROS recommendations route and `/costManagementRos/` UI location removed; pinned UI image not verified to have dropped the module | Low | Open (plausible) |
| F9 | Empty or absent `spec.database`/`spec.cache` bypasses the CEL host rule and probes `:5432` | Low | Open (pre-existing, made more visible) |
| F10 | Stale ROS, bundled-DB and Kruize references in scripts, tests and docs | Informational | Open |
| F11 | Cache CEL rule no longer requires `auth.secretName` for external caches | Informational | Open |
| F12 | Breaking v1alpha1 field removal has no ADR or release note; RBAC seed drift CI check removed | Informational | Open (v1.1: release note drafted below) |

## Findings Detail

### F1 — Silent Django RBAC → rbac-mini swap discards custom authorization data on upgrade

- **Severity:** High
- **Dimension:** Correctness / Security (authorization)
- **Location:** `internal/resources/rbac.go:67-130` (rbac-mini is now unconditional);
  `internal/controller/costmanagementserviceconfig_controller.go:531-546`
  (`deleteLegacyRBACResources`); `internal/release/images.go` (`ImageFields`
  no longer contains `rbac`); `internal/controller/upgrade_lifecycle.go:151-160`
  (`migrationJobs` always uses `OperatorImage`).
- **Description:** On `main`, `RBACBackendIsGo` returned true only for
  `spec.rbac.backend: go`, so every existing CR runs Django insights-rbac. After
  this PR, the first reconcile deletes the Django worker and seed ConfigMaps,
  runs `rbac-mini migrate`/`seed` against `costonprem_rbac`, and replaces the
  `-rbac-api` Deployment with `rbac-mini serve`. The swap has no precondition,
  no acknowledgement annotation, and no condition reporting it. `rbac` was removed
  from `release.ImageFields`, so `ValidateTransition` never sees an RBAC change.
  `imagePolicy: Pinned` therefore does not protect against it. The new
  `docs/development/rbac-mini.md` says to "define and verify a data migration …
  before upgrading", but the code does not enforce that.
- **Risk:** On a beta install with custom Django groups, policies or roles,
  upgrading the operator image switches the backend immediately. Principals who
  had access only through custom Django grants lose it: Keycloak sync with
  `pruneOrphans: true` rebuilds membership from Keycloak org groups, and the
  Django rows are never read. Status reports `RBACReady=True` and `Available=True`.
  Nothing in status shows that authorization changed. Users report "access denied",
  and operators have nothing in status to trace it to.
- **Recommendation:** Gate the swap. Detect the legacy state, for example a
  `<cr>-rbac-worker` Deployment owned by the CR, a `status.applicationRevision.images["rbac"]`
  entry, or a Django `management_group` table found by a preflight Job. When
  legacy state is present, hold the pipeline with `Degraded=True`,
  `reason=LegacyRBACDataPresent` until the administrator sets an explicit
  annotation (for example `…/rbac-migration-acknowledged: "true"`) or an import
  Job has succeeded. Emit a Warning Event either way. Add an envtest that starts
  from a Django-era object set and asserts the hold.
- **Effort:** M

### F2 — CRs using bundled DB/cache get stuck Degraded with a misleading `:5432` probe error

- **Severity:** Medium (the feature was documented as dev/CI-only)
- **Dimension:** Correctness / Operational robustness
- **Location:** `internal/resources/names.go:100-107` (`DatabaseHost`/`CacheHost`
  now return `spec.*.host` unconditionally); `internal/controller/validation.go:63-145`;
  `api/v1alpha1/costmanagementserviceconfig_types.go:129-160` (`deploy` removed,
  new CEL rules).
- **Description:** A CR created with `database.deploy: true` or `cache.deploy: true`
  had no `host`. After the upgrade, `deploy` is pruned by the structural schema,
  `DatabaseHost` returns `""`, and `tcpProbe(":5432")` dials the operator pod's own
  loopback. `reconcileValidation` sets `Degraded=True` with
  `TCP probe :5432: connection refused` and requeues indefinitely. The bundled
  `<cr>-database` StatefulSet, `<cr>-valkey` Deployment, Services, NetworkPolicies
  and PVCs are no longer reconciled. They still exist and are only garbage-collected
  when the CR is deleted. Workloads are not re-applied while validation fails, so
  no data is lost, but the instance cannot change.
- **Risk:** Dev, CI and demo clusters (CRC, Cluster Bot, `demo-preprod`) that
  still use the bundled path cannot upgrade, and the error message points at the
  wrong cause. On clusters without CRD validation ratcheting (Kubernetes < 1.30),
  any edit to such a CR is rejected until `host` and `secretName` are set.
- **Recommendation:** Treat an empty host as a configuration error before
  probing: `reason=DatabaseHostMissing`, with a message naming the removed
  `deploy` field. Document the interim workaround, setting `host: <cr>-database`
  and `secretName: <cr>-db-credentials`, which point at the still-running
  unmanaged pod. Also document the real externalization path (dump and restore
  into BYOI Postgres).
- **Effort:** S

### F3 — ROS/Kruize namespaced resources are orphaned on upgrade

- **Severity:** Low (beta guidance was `ros.enabled: false`)
- **Dimension:** Operational robustness
- **Location:** `internal/controller/ros_cleanup.go` (deleted);
  `internal/controller/costmanagementserviceconfig_controller.go:531-546`
  (legacy cleanup covers RBAC only); `internal/resources/networkpolicies.go:227-237`
  (Koku API policy drops `ros-housekeeper`).
- **Description:** `reconcileROSFeature`, which deleted ROS objects when
  `ros.enabled` flipped to false, was removed, and the replacement cleanup only
  covers Django RBAC objects. On an instance that had ROS enabled, the
  `-kruize`, `-ros-api`, `-ros-processor`, `-ros-recommendation-poller` and
  `-ros-housekeeper` Deployments, the Kruize/ROS CronJobs, Services, ConfigMaps,
  ServiceAccounts and the `-kruize`/`-ros-api` NetworkPolicies keep running with
  their last spec until the CR is deleted.
- **Risk:** The ROS processor keeps consuming Kafka and writing to
  `costonprem_ros`. The housekeeper is now blocked from the Koku API by the
  updated NetworkPolicy and fails in a loop. Partition CronJobs keep firing.
  This wastes resources and adds alert noise, and the pods run unpatched images
  forever.
- **Recommendation:** Extend the one-shot legacy cleanup to the ROS/Kruize
  object names, gated by an owner-UID check (see F7). Alternatively, ship a
  documented `oc delete -l app.kubernetes.io/component in (...)` cleanup in the
  release notes.
- **Effort:** S

### F4 — Kruize ClusterRole/ClusterRoleBinding can no longer be removed by the operator

- **Severity:** Medium
- **Dimension:** Security
- **Location:** `internal/controller/costmanagementserviceconfig_controller.go:247-250`
  (finalizer list now contains only ConsoleLink); `config/rbac/cluster_access_role.yaml`
  (`clusterroles`/`clusterrolebindings` verbs removed).
- **Description:** On `main`, ROS-enabled CRs created a cluster-scoped Kruize
  ClusterRole granting `get/list/watch` on `pods, services, configmaps, nodes,
  endpoints` plus `apps/*` workloads and `metrics.k8s.io`. It was bound to the
  `<cr>-kruize` ServiceAccount. The finalizer deleted both objects. This PR
  removes them from the finalizer list and removes the operator's permission to
  delete them. `docs/install/uninstall.md` now tells administrators to remove them
  by hand.
- **Risk:** After the CR is deleted, the ClusterRoleBinding still references
  `<namespace>/<cr>-kruize`. Anyone who can create a ServiceAccount with that name
  in the namespace regains cluster-wide read of every ConfigMap and Pod spec. Pod
  specs often contain inline environment secrets. Until the CR is deleted, the
  orphaned Kruize pod (F3) keeps that access.
- **Recommendation:** Keep the cleanup for one or more transitional releases.
  Retain only the `delete` and `get` verbs on `clusterroles`/`clusterrolebindings`,
  filtered in code by the operator's labels. Keep the Kruize objects in the
  `reconcileDelete` list, and add a one-shot delete in the reconcile pipeline.
  Remove this in a later release once no supported source release can have
  created them. If the RBAC verb cannot be kept, call this out prominently in the
  release notes with the exact `oc delete clusterrole,clusterrolebinding -l …`
  command.
- **Effort:** S

### F5 — Unrelated behavior-changing bumps bundled into a removal PR

- **Severity:** Low
- **Dimension:** Governance
- **Location:** `Dockerfile` (`RBAC_MINI_REF` `002253b` → `981142b`; UBI micro
  `9.8-1791895366` → `9.9-1794478307`).
- **Description:** The rbac-mini pin bump pulls in authorization changes: PR #10
  adds the Sources administrator bootstrap and PR #17 adds org-admin write
  authorization. The base image moves to a new minor release. Neither change is
  needed to remove ROS, the bundled database/cache, or Django, and the PR summary
  does not mention either.
- **Risk:** Reviewers focused on a 21k-line deletion are unlikely to review a
  change to authorization semantics. If the pin regresses authorization, bisecting
  to it is harder.
- **Recommendation:** Split both bumps into their own PR, or list them explicitly
  in the PR body with test evidence covering the rbac-mini authorization changes.
- **Effort:** S

### F6 — `compatible-from.json` declares an edge from a never-shipped intermediate bundle

- **Severity:** Low
- **Dimension:** Governance / Correctness
- **Location:** `internal/release/compatible-from.json`
- **Description:** Recomputing `Bundle.ID()` (sha256 of the marshalled
  `images.json`) gives these IDs: `d40c1287…` is `main`, `09c3383e…` is this PR's
  final bundle (self edge, consistent with existing practice), and `4bac971a…` is
  the bundle at intermediate commit `98dc38e` (ROS removed, Django RBAC still
  present). The intermediate bundle was never released.
- **Risk:** Upgrade edges should be an audited list of supported source releases.
  An edge from an unreleased combination is harmless today, but it misleads anyone
  reasoning about which sources were tested.
- **Recommendation:** Remove `4bac971a…`.
- **Effort:** S

### F7 — `deleteLegacyRBACResources` runs unconditionally and deletes by name only

- **Severity:** Low
- **Dimension:** Performance / Correctness
- **Location:** `internal/controller/costmanagementserviceconfig_controller.go:531-546`
- **Description:** On every pass of `reconcileSharedConfig`, including watch
  events, the 5-minute drift requeue and the upgrade preflight, the operator sends
  four DELETE calls. In steady state all four return 404. The objects are matched
  by name only, with no ownerReference check.
- **Risk:** With AllNamespaces and N CRs, this adds 4N wasted API calls per pass
  permanently. A user-created Deployment or ConfigMap that happens to be named
  `<cr>-rbac-worker` or `<cr>-rbac-seed-*` is deleted silently.
- **Recommendation:** Get each object first and delete it only if it is controlled
  by this CR's UID. Use a `Preconditions{UID}` delete. Optionally record a
  completion marker so the sweep runs once per CR. Track removal of the sweep for
  a future release.
- **Effort:** S

### F8 — ROS route and UI location removed; UI image not verified

- **Severity:** Low (plausible, not verified)
- **Dimension:** Correctness (user-facing)
- **Location:** `internal/resources/envoy.go` (ROS route/cluster removed);
  `internal/resources/ui.go` (`/costManagementRos/` nginx location removed).
- **Description:** `/api/cost-management/v1/recommendations/openshift` now falls
  through to the Koku catch-all route, and `/costManagementRos/` is no longer
  served. If the pinned `koku-ui-onprem:d64d393…` still registers the ROS or
  Optimizations module, users see broken navigation or errors from Koku.
- **Recommendation:** Confirm that the pinned UI build excludes the ROS module.
  Optionally add an Envoy `direct_response` (404) for the recommendations prefix
  so the failure is explicit.
- **Effort:** S

### F9 — Absent `spec.database`/`spec.cache` bypasses the CEL host rule

- **Severity:** Low (pre-existing; the removal makes BYOI the only path, so this now always matters)
- **Dimension:** Correctness
- **Location:** `api/v1alpha1/costmanagementserviceconfig_types.go:129,150`;
  `internal/controller/validation.go:63-110`
- **Description:** The new CEL rules are attached to `DatabaseConfig` and
  `CacheConfig`. Neither `spec.database` nor `spec.cache` is required, so a CR that
  omits either block is admitted and later probes `:5432` / `:6379`. Also, when
  `secretName` is empty, `reconcileValidation` reports `DatabaseReady=True`
  without validating any Secret and silently uses the `<cr>-db-credentials`
  fallback. That fallback is now dead for new CRs.
- **Recommendation:** Make `database` and `cache` required, or add a
  CR-level CEL rule using `has(self.spec.database) && has(self.spec.cache)`.
  Reject an empty host in `reconcileValidation` (see F2). Remove the
  `NameDBCredentials` fallback once F2's migration story is settled.
- **Effort:** S

### F10 — Stale references

- **Severity:** Informational
- **Dimension:** Maintainability
- **Location:** `scripts/install-cmsc.sh` (Kruize DB credentials, Kruize health
  checks); `test/pytest/suites/performance/test_db_resource_sweep.py` (patches
  `<release>-database` StatefulSet); `scripts/qe/test-impact-map.yaml:37`
  (ROS/Kruize entry); `docs/design/initial_design_doc.md`.
- **Description:** Several are on the legacy Helm path, which the PR scopes out.
  The QE impact map and the DB sweep test will mislead future runs.
- **Recommendation:** Fix or delete the operator-path items, and list the Helm-path
  items in the follow-up that the PR body already mentions.
- **Effort:** S

### F11 — Cache CEL rule no longer requires `auth.secretName`

- **Severity:** Informational
- **Dimension:** Security (defense in depth)
- **Location:** `api/v1alpha1/costmanagementserviceconfig_types.go:150`
- **Description:** The old external-cache rule required `auth.secretName`. The
  new rule requires it only when `auth.enabled` is true, and `auth.enabled`
  defaults to false. In practice the old rule did not enforce authentication
  either, because the password was used only when `enabled` was true. So this is
  not a real regression, but the CRD now explicitly allows an unauthenticated
  production cache.
- **Recommendation:** Emit a Warning Event or condition when a production-profile
  CR uses an unauthenticated cache, and document the expectation in
  `docs/install/prerequisites.md`.
- **Effort:** S

### F12 — Governance of the breaking API change

- **Severity:** Informational
- **Dimension:** Governance
- **Description:** Fields `spec.database.{deploy,image,storage,resources}`,
  `spec.cache.{deploy,image,persistence,resources}`,
  `spec.global.storageClass`, `spec.ros`, `spec.kruize`,
  `spec.rbac.{image,worker,backend}` and `spec.objectStorage.buckets.ros` are
  removed from v1alpha1 without a conversion webhook. That is acceptable for an
  alpha API with CSV `0.0.1` and no `replaces` chain, but there is no ADR or
  release note. The `check-rbac-seed` CI job, which checked the seed snapshot
  against `project-kessel/rbac-config`, was removed. Seed provenance now depends
  entirely on rbac-mini's embedded data.
- **Recommendation:** Add a short ADR or release note listing the removed fields
  and the upgrade expectations, and link F1–F4 to it. Confirm that rbac-mini runs
  an equivalent seed drift check in its own CI.
- **Effort:** S

## Strengths

- **Least privilege:** removes the operator's `clusterroles`, `clusterrolebindings`,
  `storageclasses`, `statefulsets` and `persistentvolumeclaims` verbs. `role.yaml`
  and `cluster_access_role.yaml` both shrink.
- **Attack surface:** the Python Keycloak sync script, the Django/Celery RBAC stack
  and rbac-api's Valkey dependency are gone. RBAC containers no longer receive the
  Django secret key or cache credentials.
- **Test discipline:** all suites pass on the PR head (`go build`, `go vet`, and
  `go test ./api/... ./internal/... ./cmd/...` with envtest 1.33). New code is
  covered: `dependencyValidationPhases` 100%, `probeTCP` 100%,
  `deleteLegacyRBACResources` 80%, `RBACAPIDeployment` 90%,
  `RBACMigrationJob` 88.9%. The `dependencyProbe` injection point removes real TCP
  dials from the tests.
- **Reviewability:** the change is split into three logical commits, and docs were
  updated broadly, including the uninstall note about legacy Kruize RBAC and the
  historical-snapshot banners on the gap analyses.

## Priority Remediation Order

1. **F1** — gate the RBAC backend swap on legacy-data detection plus an explicit
   acknowledgement (M). Merge blocker if any beta install has custom RBAC data.
2. **F4** — keep the Kruize cluster RBAC cleanup for a transitional release (S).
3. **F2** — add an explicit `DatabaseHostMissing`/`CacheHostMissing` reason and a
   documented migration path (S).
4. **F7** — add the owner-UID check to the legacy cleanup sweep and make it one-shot (S).
5. **F3** — extend the legacy cleanup to ROS/Kruize namespaced objects (S).
6. **F5, F6** — split out the pin bumps and drop the dead upgrade edge (S).
7. **F8, F9** — verify the UI module and make the DB/cache blocks required (S).
8. **F10–F12** — fix stale references, add the ADR or release note, and confirm the seed drift check in rbac-mini (S).

## Accepted Risks

| # | Rationale (maintainer decision, 2026-12-09) | Condition |
|---|---------------------------------------------|-----------|
| F1 | Existing installs are re-installed, not upgraded in place. Django RBAC groups, policies and custom roles are not carried over. | The release note states that RBAC data is dropped and must be recreated. |
| F2 | Bundled DB/cache was dev/CI-only, and re-install onto BYOI is the expected path. | The release note states that bundled DB/cache data is not migrated. |
| F3 | Uninstalling the old CR garbage-collects all owned ROS/Kruize objects. | Re-install, not in-place upgrade. |
| F4 | Kruize ClusterRole/ClusterRoleBinding have no ownerReference and survive uninstall. | The release note includes the manual `oc delete` step (already in `docs/install/uninstall.md`). |

## v1.1 Update — re-install policy

**Decision.** Installs created before this PR are expected to be uninstalled
and re-installed. There is no in-place migration path. The dropped data must be
documented in the release notes.

**Effect on findings.**

- **F1–F4:** accepted, see above. The remaining work is documentation.
- **F6 (widened):** `compatible-from.json` still lists `d40c1287…`, the `main`
  release before this PR. That tells `ValidateTransition` an automatic
  `FollowOperator` upgrade from it is supported, which contradicts the
  re-install policy. Drop both `d40c1287…` and `4bac971a…`, keeping only
  `09c3383e…`. A pre-PR CR that is left in place then fails with an explicit
  "no declared operator-managed upgrade edge" error instead of being swapped
  silently. Pinned CRs are not covered by this check (see F1 in v1.0), so the
  release note is still the primary control.
- **F7 (changed recommendation):** `deleteLegacyRBACResources` exists only to
  support in-place upgrades. Under the re-install policy it is dead weight: four
  DELETEs per reconcile, forever. Remove it and its test instead of hardening it.
- **F12:** the release note below covers the missing release note.

**Where to publish.** The repository has no release-notes file. `releases/`
holds Konflux Release CRs, not notes. Suggested home:
`docs/install/README.md` (an "Upgrading from releases before #259" section), or
a new `docs/install/upgrade-notes.md` linked from it. That follows the
"Upgrade note" pattern already used in `docs/install/keycloak.md`.

### Draft release note

```markdown
## Breaking changes — re-install required

This release removes the operator-managed PostgreSQL and Valkey, the Resource
Optimization Service (ROS) and Kruize, and the Django insights-rbac backend.
In-place upgrade from earlier releases is not supported. Uninstall the existing
CostManagementServiceConfig and operator, then install this release against
externally managed (BYOI) infrastructure.

### Data that is not carried over

- **RBAC.** The RBAC service is now rbac-mini, built into the operator image.
  Groups, policies, role bindings, and custom roles created in the Django
  insights-rbac backend are not migrated. rbac-mini uses its own tables in
  `costonprem_rbac`. The Django tables are left in place but are no longer
  read. Organization membership is rebuilt from Keycloak by the
  `spec.rbac.keycloakSync` CronJob. Recreate any custom roles and group
  assignments after installation.
- **Bundled database and cache.** `spec.database.deploy` and
  `spec.cache.deploy` are removed. Data in the bundled PostgreSQL is not
  migrated. To keep it, dump it before uninstalling and restore it into your
  external PostgreSQL. Set `spec.database.host`, `spec.database.secretName`,
  and `spec.cache.host`.
- **ROS / Kruize.** `spec.ros`, `spec.kruize`, and
  `spec.objectStorage.buckets.ros` are removed. Recommendations stored in the
  ROS and Kruize databases are no longer served.

### Removed CR fields

`spec.database.{deploy,image,storage,resources}`,
`spec.cache.{deploy,image,persistence,resources}`, `spec.global.storageClass`,
`spec.ros`, `spec.kruize`, `spec.rbac.{image,worker,backend}`,
`spec.objectStorage.buckets.ros`. The API server prunes these fields on write.

### Manual cleanup

If ROS was enabled, delete the cluster-scoped Kruize RBAC objects. They have
no owner reference and survive uninstall:

    oc get clusterrole,clusterrolebinding -o name | grep -- '-kruize'
    oc delete <names from the previous command>

Remove the `costonprem_ros` and `costonprem_kruize` databases and the Django
RBAC tables from your PostgreSQL when they are no longer needed.
```

## Current State

v1.1: 12 findings. 4 accepted (F1–F4, release note required), 8 open
(F5–F12). Severity after acceptance: 0 Critical, 0 High, 0 Medium, 9 Low,
3 Informational.
