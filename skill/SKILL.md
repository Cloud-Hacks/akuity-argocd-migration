---
name: argocd-to-akuity-migration
description: Guides open-source Argo CD customers migrating to the Akuity Platform, covering Applications, ApplicationSets, AppProjects, and App-of-Apps. Use whenever the user asks about migrating to Akuity, moving off self-hosted Argo CD, connecting the Akuity Agent, or reviewing an Argo CD manifest/repo for Akuity-readiness — even a single pasted YAML with "will this work on Akuity?"
---

# Argo CD → Akuity Migration

The API, CLI, UI, and CRDs are unchanged — migration is about four implementation details.

## 0. Pre-flight: never assume the destination exists

Do this **before** editing any manifest. Migration needs a target instance, and the
target instance needs to exist at the right version — both are easy to skip past.

**Every identifier in a migration comes from the user — organization, instance and
cluster alike.** Never invent one, and never reuse one from memory or an earlier session
just because it is familiar. Work through a–g in order and confirm each before moving on;
the later steps bake these names into manifests, where a wrong guess is expensive to undo.

**a. Ask which cluster's Argo CD you are migrating from.** A user may run Argo CD on
several clusters, and the current kube-context is not evidence of which one they mean —
it is just whatever they touched last. Ask before reading anything. To offer real
candidates rather than making them recall:
```bash
kubectl config get-contexts -o name
# then, per candidate context:
kubectl --context <ctx> get applications,applicationsets -A --no-headers 2>/dev/null | wc -l
```
Present the contexts that actually have Argo CD objects, with counts, and let the user pick.

Then **confirm the scope separately**, because "that cluster's apps" is ambiguous: one
Argo CD instance can deploy to many destination clusters, so the apps living *on* a
cluster are not the same set as the apps *targeting* it. Establish whether the user wants
every Application on that instance, or only those in one AppProject / targeting one
destination. `scripts/scan_manifests.sh` run against a
`kubectl get applications,applicationsets,appprojects -A -o yaml` dump from the chosen
context is the fastest way to show them what is in scope.

**b. Check CLI auth first.** Everything below fails without it:
```bash
akuity argocd instance list --organization-name <org>
```
A failure like `Unauthenticated`, `invalid audience claim (aud)`, or `token is expired`
means the session lapsed. **SSO login is interactive — you cannot run it for the user.**
Ask them to run `akuity login` themselves (in Claude Code: `! akuity login`), then
re-check. The `argocd` CLI has its own separate session, needed for anything the `akuity`
CLI does not expose (cluster server URLs, per-app sync/health detail):
```bash
argocd login <instance-host> --grpc-web          # prompts for username + password
argocd login <instance-host> --sso --grpc-web    # SSO variant, opens a browser
```
Prefer the plain form — it is one prompt for credentials, where `--sso` needs a browser
round-trip. Both are interactive, so the user runs them, not you.

**Before sending the user to `argocd login` with a username and password, ask whether they
have created that account on the Akuity Platform under Settings → System Accounts, and
what role it was given.** The username/password form authenticates against a system
account, so there is nothing to log into until one exists — and a system account created
without a role authenticates fine while seeing nothing at all.

That failure is quietly misleading: `argocd app list` returns an **empty table** rather
than an error, and `app get` returns `PermissionDenied`, so it reads as "the instance is
empty" instead of "you may not look". Confirm which you are facing:
```bash
argocd account get-user-info --grpc-web    # empty `Groups` = a role was never assigned
```
Without app-level visibility you cannot read the `SyncError` conditions that explain a
stuck migration — only aggregate counts. Fixes, in order of preference: give the system
account a role when creating it (Settings → System Accounts), log in via SSO as a user who
already has one, or add `policy.csv: g, <account>, role:admin` to `argocd-rbac-cm` and
apply it with `akuity argocd apply`. Granting privileges is the user's call: ask first, say
it is reversible, and remove it when the migration is done.

Check what the token actually is before assuming it is fine — `akuity whoami` prints the
expiry, which is faster than reading a failure three commands later.

**c. Resolve the organization — do not trust the CLI's built-in default.**
```bash
akuity organization list
```
`akuity ... --help` advertises a default for `--organization-id`, but that comes from the
local `~/.config/akuity` written by `akuity config set` — it is one machine's convenience
setting, not a statement about which org this migration belongs to. On a laptop used
across several orgs or customers it is routinely the wrong one. Confirm the org with the
user, then pass it explicitly on every command rather than relying on the default.

**d. Identify the target instance — ask, don't guess.** If the user has not named one,
or the org has several, **stop and ask which instance to migrate onto.** Picking one
silently can write Applications into the wrong customer's control plane.

**e. If no instance exists, create one — matching the source version.** This is the most
commonly missed step. Read the source version off the running install, then create to match:
```bash
# source version
kubectl get deploy argocd-server -n argocd -o jsonpath='{.spec.template.spec.containers[0].image}'
# what Akuity offers
akuity argocd instance versions
# create at the matching version (NOT the "stable" default)
akuity argocd instance create --organization-name <org> --version <vX.Y.Z> <instance-name>
```
`--version` defaults to `stable`, which is usually **not** the source version. A skew
between source and target is worth surfacing to the user explicitly even when they
supplied the instance — behaviour differences show up as confusing sync diffs later.

The exact patch release often is not on offer (a source on v3.5.3 when Akuity lists v3.5.2
as its newest). Do not silently round to `latest`: say which versions exist, name the
closest, and let the user choose. Prefer a pinned version over `latest`, which moves.

**f. Build the destination mapping — there may be more than one cluster.** Do not assume a
migration lands on a single cluster. Ask for a *mapping* from each source destination to an
Akuity cluster name, and let the user reuse an existing cluster or create a new one per
entry.

First show them what destinations actually exist, so the mapping is built from the source
rather than from memory:
```bash
kubectl get applications -A \
  -o custom-columns='APP:.metadata.name,DEST_NAME:.spec.destination.name,DEST_SERVER:.spec.destination.server' \
  --no-headers | sort -k2 -u
```
Then, for each distinct destination, ask which Akuity cluster it becomes. Common shapes:

- **Several source destinations → several Akuity clusters** (the usual case for
  dev/staging/prod). Each needs its own registration and its own `cluster create`.
- **Several source destinations → one Akuity cluster** (consolidating). Legitimate, but
  confirm it is intended rather than inferred — collapsing prod into staging is not
  recoverable by editing a manifest afterwards.
- **`in-cluster` → one real cluster**, plus `in-cluster` retained for control-plane objects
  only. Note that `in-cluster` on the source and `in-cluster` on Akuity mean different
  things, so it appears on both sides of the mapping meaning different clusters.

For every entry:

- If that cluster is already connected, confirm the exact spelling against
  `akuity argocd cluster list --organization-name <org> --instance-name <instance>` —
  `destination.name` must match it character for character or the app parks in
  `ComparisonError` with an unknown-cluster message.
- If it is not connected yet, use the user's chosen name in section 2's `cluster create`
  so the manifests and the registration agree.
- Do not derive a name from the source kube-context, the k3d cluster, or a previous
  migration. A plausible-looking guess that happens to be wrong produces apps that
  sync nowhere.

Write the mapping down and confirm it before editing manifests. Every later step — the
AppProject destination list, each Application's `destination.name`, an ApplicationSet
template — reads from it, and a mapping corrected halfway through means re-editing objects
already migrated.

**g. If keeping anything on `in-cluster`**, confirm Declarative Management is enabled:
Settings → General → Control Plane Cluster. Without it, App-of-Apps parents and
ApplicationSet objects cannot be applied at all.

## 1. `in-cluster` now means the Akuity control plane

Not "the cluster Argo CD runs in." Only `Application`, `ApplicationSet`, and `AppProject` may be deployed there (requires Declarative Management, see 0d).

- **Plain Applications** that deploy real workloads (Deployments, Services, etc.) must change `destination.name`/`.server` from `in-cluster` to the cluster name confirmed in 0d. Prefer `destination.name` (stable) over `.server` (can change on cluster recreation).
- **App-of-Apps parents** and **ApplicationSet objects** (whose job is to emit more `Application`/`ApplicationSet`/`AppProject` resources) keep `destination.name: in-cluster`, `namespace: argocd`. But whatever they template out for the *children* must target a real cluster — usually done once at the Helm/Kustomize/template layer, not per generated file.
  **Strip `CreateNamespace=true` from anything targeting `in-cluster`.** The control-plane
  controller may not create — or even `get` — Namespaces, so sync fails with
  `namespace auto creation failed: namespaces "argocd" is forbidden: User
  "system:serviceaccount:argocd:argocd-application-controller" cannot get resource
  "namespaces"`. The `argocd` namespace already exists there, so the option is pure
  downside. Children keep it: they target a real managed cluster. This is a common
  carry-over, because on self-hosted Argo CD the same parent had it harmlessly.
  After fixing it, the stale `SyncError` persists and auto-sync sits in backoff — run
  `argocd app sync <parent>` once rather than assuming the fix did not work.
- **AppProjects**: update `spec.destinations` to include **every** cluster its member Applications target per the 0f mapping — a project spanning three clusters needs three entries, and a missing one blocks sync with `application destination ... is not permitted in project`. Keep `in-cluster` only if the project also owns App-of-Apps/ApplicationSet objects. One entry per cluster is enough regardless of whether the apps address it by name or by server URL; Argo CD resolves both forms to the same cluster.

Example child-destination override in a parent's Helm values:
```yaml
source:
  helm:
    values: |
      spec:
        destination:
          name: my-cluster
```

**Check the child template actually supports `name`.** Many charts (including the
upstream `argocd-example-apps/apps` chart) hardcode `server:` in their Application
template and have no `destination.name` path, so a values override alone cannot switch
them. Options, in order of preference: fork the chart to emit `name:`; or address the cluster by
its Akuity server URL. Grep the template before promising a values-only change.

Getting that URL is harder than it looks: the `akuity` CLI does not expose it anywhere —
not `cluster get`, not the instance export — so it takes `argocd cluster list` against the
instance, which needs a role (see 0b). Akuity registers clusters at
`http://cluster-<cluster-name>:8001`, and constructing it from that pattern does work, but
treat it as a hypothesis and confirm by watching the children reach `Synced`/`Healthy`
rather than by assuming. A wrong URL is not silent — the app parks with an unknown-cluster
`ComparisonError`.

Either way the children then display as a raw URL instead of the cluster name in the UI and
in `argocd app list`, and that URL is tied to the registration — which is exactly why
`destination.name` is worth a chart fork for anything long-lived.

An AppProject entry written as `- name: <cluster>` **does** authorise children that address
the same cluster by server URL; Argo CD resolves both forms to one cluster when validating
destinations (verified). There is no need to list the cluster twice.

## 2. Connect a cluster per destination

Repeat this for **every** cluster in the 0f mapping that is not already connected. One
instance manages many clusters; connecting a second is the same work as the first, not a
special case.

UI: Clusters → + Connect a cluster → name it → run the install command. Or, per cluster:
```bash
akuity argocd cluster create --organization-name <org> --instance-name <instance> <cluster-name>
akuity argocd cluster get-agent-manifests --organization-name <org> --instance-name <instance> <cluster-name> \
  | kubectl --context <that-cluster's-context> apply -f -
```
**Pass the kube-context explicitly when connecting more than one.** The agent manifests are
per-cluster, and applying them to whatever context happens to be current registers the
wrong cluster under the right name — a failure that looks like a healthy agent reporting
someone else's workloads. Verify each agent against the cluster it belongs to:
```bash
kubectl --context <that-cluster's-context> get pods -n akuity
akuity argocd cluster list --organization-name <org> --instance-name <instance>
```
Installs into an `akuity` namespace (kept separate from the old `argocd` namespace since
both create same-named resources). Only needs outbound access — the cluster API doesn't
need to be public. Each cluster reports `Progressing` for a while; wait for all of them to
be `Healthy` before migrating anything.

## 3. Fix resource tracking before cutover

Set on the **original** instance's `argocd-cm` (default is `label`, which causes false OutOfSync diffs once Akuity's `annotation`-tracked copy takes over):
```yaml
data:
  application.resourceTrackingMethod: annotation
```
An unset key means `label` — check with
`kubectl get cm argocd-cm -n argocd -o jsonpath='{.data.application\.resourceTrackingMethod}'`.
Restart `argocd-server` and the application controller afterwards. Cheapest to do while
the instance still has few apps.

## 4. Use non-cascading delete when retiring the old side

Cascading delete prunes live resources — don't do that mid-migration:
```bash
argocd app delete <name> --cascade=false
```
Apps carrying `resources-finalizer.argocd.argoproj.io` will still cascade on a plain
`kubectl delete` — remove the finalizer or use the `argocd` CLI. **Check for it rather
than assuming**: the ApplicationSet controller adds that finalizer to generated
Applications even when the template does not ask for it.
```bash
kubectl get application <name> -n argocd -o jsonpath='{.metadata.finalizers}'
```

**Retiring an ApplicationSet needs a specific order.** Deleting the ApplicationSet
garbage-collects its generated Applications through their owner references, and if those
carry the finalizer Argo CD prunes the live workloads on the way out — an outage on
resources the new instance has already adopted. Orphan first, then strip, then delete:
```bash
kubectl delete applicationset <name> -n argocd --cascade=orphan   # Applications survive
kubectl patch application <child> -n argocd --type merge -p '{"metadata":{"finalizers":null}}'
kubectl delete application <child> -n argocd                      # now cannot cascade
```
Verify the workloads are still running after each step, not just at the end.

## Applying and verifying objects on the new instance

Recreating an Application on Akuity does not need the `argocd` CLI — the `akuity` CLI
applies standard `argoproj.io` manifests (Applications, AppProjects, ApplicationSets)
straight to an instance:
```bash
akuity argocd apply --organization-name <org> --name <instance> -f <dir-or-file>
```
Apply **only the objects for the app you are migrating right now**, one step at a time.
Never pass `--prune` mid-migration: it deletes instance objects absent from the files you
passed, which during an incremental migration is most of them. It is opt-in, so simply
omit it.

Read back what actually landed (note: instance name is positional here, not `--name`):
```bash
akuity argocd export --organization-name <org> <instance>
```

To check health without `argocd` CLI access, the instance object carries aggregate counts:
```bash
akuity argocd instance get <instance> --organization-name <org> -o yaml   # applicationsStatus
```
`applicationCount`, `healthyCount`, `syncedCount`, `errorCount` are enough to gate the next
step. They are only aggregates, though — a stuck app shows as a count, never a reason, so
diagnosing one still needs `argocd app get` and therefore RBAC (see 0b).

**`applicationCount` excludes App-of-Apps parents**, which are counted separately under
`appOfAppCount`. A migration of five workload apps plus one root therefore reports
`applicationCount: 5`, not 6. Any "wait until N apps exist" poll written against
`applicationCount` alone will spin forever once a root is in scope — add the two fields, or
better, wait on `healthyCount`/`syncedCount` against a total you have actually observed
rather than one you predicted. Give such a loop a bounded number of attempts so a wrong
guess fails loudly instead of polling the API until someone notices.

Both the instance and each connected cluster report `Progressing` for a while after
creation. Wait for `Healthy` before moving on, rather than treating an early failure as
real:
```bash
akuity argocd instance list --organization-name <org>
akuity argocd cluster list --organization-name <org> --instance-name <instance>
```

## Recommended flow (active-active, zero downtime)

Run these **in order, completing each before starting the next** — the sequence is what
keeps the migration zero-downtime. Do not batch steps 4–5 across several apps at once.

1. Pre-flight: auth, source cluster chosen, target instance at the matching version, cluster name confirmed, Declarative Management on (section 0, a–g).
2. Fix tracking method on the original instance (section 3).
3. Connect the managed cluster(s) via the Akuity Agent (section 2) under the name from 0d, and confirm healthy.
4. Pick the lowest-impact `Application` first — **one app**. Recreate it on the new instance with the corrected destination, via `akuity argocd apply` (see "Applying and verifying objects"). Both instances now watch the same resources.
5. Confirm that one app is `Synced`/`Healthy` on the new side, then non-cascade-delete it from the original. If it is not healthy, stop and fix before touching anything else — and verify the live workload survived the delete, not just that the Application object is gone.
6. Only then repeat 4–5 for the next Application, then App-of-Apps roots, then ApplicationSets. Decommission the original last.

Order within step 6 matters: migrate plain Applications before App-of-Apps roots and
ApplicationSets, so that a parent is never live on the new instance while the children
it generates are still owned by the old one.

With several clusters in the mapping, work through **one cluster at a time** — finish every
Application targeting the first cluster before starting the second, rather than migrating
by app type across all of them. A whole cluster's apps proving healthy is a real checkpoint
you can stop at; a half-migrated app spread across three clusters is not. Take the
lowest-impact cluster first, for the same reason as the lowest-impact app.

ApplicationSets also need: an **ApplicationSet Delegate** (Settings → Application Set) if generators (`git`/`scmProvider`/`pullRequest`/`plugin`) need private repo/webhook credentials, and all secret references consolidated into the platform-managed `application-set-secret`.

**Fanning one ApplicationSet across several clusters** is where the `clusters` generator
earns its place: it generates one Application per registered cluster, so the set follows
the clusters you connect instead of naming them in a list you must maintain.
```yaml
generators:
  - clusters:
      selector:
        matchLabels: {env: prod}     # label clusters at `cluster create --label`
template:
  spec:
    destination:
      name: '{{name}}'                # the generator's cluster name
```
Beware the blast radius: an unselected `clusters` generator matches *every* cluster on the
instance, including ones belonging to other teams and the control plane itself. Always
constrain it with a selector, and confirm the generated set against
`akuity argocd cluster list` before applying. A `list` generator with explicit entries stays
the safer choice while only a couple of clusters are involved.

## Scanning a customer's repo

For a repo, directory of manifests, or `kubectl get applications,applicationsets,appprojects -A -o yaml` dump:
```bash
./scripts/scan_manifests.sh <path> [migration-report.md]
```
Pure bash/awk/grep — no dependencies beyond standard Unix tools. Flags: Applications on `in-cluster` (with a best-guess at App-of-Apps parent vs. real workload — always confirm manually), the current tracking method, ApplicationSets likely needing a delegate/secret consolidation, and AppProjects with `in-cluster`-only destinations.

Source: https://docs.akuity.io/tutorials/migrating-from-argocd/
