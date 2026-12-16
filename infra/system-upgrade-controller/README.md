# system-upgrade-controller

[k3s automated upgrades](https://docs.k3s.io/upgrades/automated). Control plane first via
`server-plan`, then workers one at a time via `agent-plan`.

[kustomization.yaml](kustomization.yaml) pulls the upstream CRDs and controller manifests as
remote resources alongside [plans.yaml](plans.yaml), so the repo-server needs egress to
github.com.

## Version

The plans carry no version of their own. Each cluster's `clusters/<cluster>/infra/system-upgrade-controller.yaml`
patches `spec.version` into both, so dev and prod can run different k3s releases. Renovate bumps them like the
infra charts: a patch release reaches dev 3 days after it ships and merges itself, then prod's PR opens at 10 days
and is merged by hand, so prod upgrades the Wednesday after dev. A Kubernetes minor gets its own PR per cluster,
one minor at a time, merged by hand in both.

## Schedule

Both plans only create upgrade jobs Wednesday 06:00–08:00 UTC, the day after kured's Tuesday window

## Verify

```bash
kubectl get plans -n system-upgrade
kubectl get jobs -n system-upgrade
kubectl get nodes -o wide
```
