# akuity-argocd-migration

Sample manifests and tooling for migrating open-source Argo CD to the
[Akuity Platform](https://docs.akuity.io/tutorials/migrating-from-argocd/), covering the
three shapes that behave differently during a migration: a plain Application, an
App-of-Apps, and an ApplicationSet.

Everything here was exercised end to end against a real migration: a k3d cluster running
OSS Argo CD v3.5.3, migrated app-by-app onto an Akuity instance with zero downtime. The
comments in `manifests/akuity/` record what actually broke and why.

## Layout

```
manifests/oss/       what the objects look like on self-hosted Argo CD (all in-cluster)
manifests/akuity/    the same objects after migration, with the reasoning inline
skill/               the argocd-to-akuity-migration skill for Claude Code
```

`manifests/oss` and `manifests/akuity` are deliberately the same four files, so the
migration is a directory diff:

```bash
diff -ru manifests/oss manifests/akuity
```

## The four objects

| File | Kind | What changes on Akuity |
|---|---|---|
| `00-appproject.yaml` | AppProject | gains the real cluster; keeps `in-cluster` because it also owns control-plane objects |
| `10-app-guestbook.yaml` | Application | `in-cluster` → real cluster (it deploys a workload) |
| `20-app-of-apps.yaml` | Application | parent **stays** on `in-cluster`; its children are repointed at the values layer |
| `30-appset.yaml` | ApplicationSet | object stays on `in-cluster`; the **template** destination becomes the real cluster |

The sources are all upstream
[`argoproj/argocd-example-apps`](https://github.com/argoproj/argocd-example-apps), so the
manifests apply as-is with no private repo credentials. Replace `argo-mgr-demo` with your
own connected cluster name before use.

## Scale test set (`40-` to `62-`)

A larger set of the same shapes, about 46 Applications and 350 resources, for exercising a
migration under load. It is the `migration-test/` folder of
[`Cloud-Hacks/argocd-io`](https://github.com/Cloud-Hacks/argocd-io/tree/main/migration-test);
the Helm chart and Kustomize overlays these objects deploy live there too.

| File | Kind | Apps | What changes on Akuity |
|---|---|---|---|
| `40-mt-appproject.yaml` | AppProject | – | `mt-*` moves to the real cluster; `in-cluster` kept for `argocd` only |
| `50-mt-app-of-apps-root.yaml` | Application | 1 | nothing: the root stays on `in-cluster` |
| `51-mt-app-of-apps-children.yaml` | Application x10 | 10 | `in-cluster` becomes the real cluster (copy of what the root syncs) |
| `60-mt-appset-helm-list.yaml` | ApplicationSet (list, Helm) | 10 | template destination only |
| `61-mt-appset-git-dir.yaml` | ApplicationSet (git directory, Kustomize) | 10 | template destination; generator needs repo credentials |
| `62-mt-appset-matrix-public.yaml` | ApplicationSet (matrix) | 15 | template destination; public repo, no credentials |

Everything except `62-` reads the private `argocd-io` repo, so both instances need a repo
credential before these will sync. The ApplicationSets set `preserveResourcesOnDeletion`,
but still check generated Applications for the finalizer before retiring the old side.

## Three things that are easy to get wrong

**`in-cluster` means the Akuity control plane**, not "the cluster Argo CD runs in". Only
`Application`, `ApplicationSet` and `AppProject` may live there, and only with Declarative
Management enabled.

**Strip `CreateNamespace=true` from anything targeting `in-cluster`.** The control-plane
controller may not create — or even `get` — Namespaces, so sync fails with
`namespaces "argocd" is forbidden`. It is a harmless leftover on self-hosted Argo CD, which
is exactly why it survives a copy-paste migration. After fixing it the stale `SyncError`
persists and auto-sync sits in backoff, so run `argocd app sync <parent>` once rather than
assuming the fix failed.

**Not every chart can emit `destination.name`.** The upstream `apps/` chart hardcodes
`server:`, so its children must be addressed by the Akuity cluster URL
(`http://cluster-<name>:8001`) and then display as a raw URL. Fork the chart for anything
long-lived.

## Retiring the old side

Use a non-cascading delete so live resources are not pruned mid-migration:

```bash
argocd app delete <name> --cascade=false
```

An ApplicationSet needs a specific order, because the controller adds
`resources-finalizer.argocd.argoproj.io` to generated Applications **even when the template
does not ask for it** — deleting the set would prune workloads the new instance has already
adopted:

```bash
kubectl delete applicationset <name> -n argocd --cascade=orphan
kubectl patch application <child> -n argocd --type merge -p '{"metadata":{"finalizers":null}}'
kubectl delete application <child> -n argocd
```

Check the workloads are still running after each step, not just at the end.

## Scanning an existing setup

```bash
./skill/scripts/scan_manifests.sh <repo-or-manifest-dir> migration-report.md
```

Pure bash/awk/grep, no dependencies. It flags Applications on `in-cluster` (guessing
App-of-Apps parent vs. real workload), the resource tracking method, ApplicationSets that
likely need a delegate or secret consolidation, and `in-cluster`-only AppProjects. The
guesses are heuristics — confirm them before editing anything.

Works against a live cluster too:

```bash
kubectl get applications,applicationsets,appprojects -A -o yaml > dump.yaml
./skill/scripts/scan_manifests.sh dump.yaml
```

## Using the skill

Copy `skill/` into `~/.claude/skills/argocd-to-akuity-migration/` and Claude Code will pick
it up. It drives the migration in order: a pre-flight that asks which cluster, org,
instance and cluster name to use rather than assuming any of them, then one app at a time
with verification between each.
