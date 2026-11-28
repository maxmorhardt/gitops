# PostgreSQL

CloudNativePG in two Applications: the operator in `cnpg-system` and the cluster in
`cnpg-database`. Backs Dex, olympics, and squares, each in its own database owned by its own
role; `maxhq` is the cluster's initial database. Each cluster archives WAL and takes daily backups
to `s3://maxhq-backups/<cluster>/18/`.

Dev backs up through the Barman Cloud plugin, which a third Application, `postgres-plugin`, runs
next to the operator; its certificates come from cert-manager. Prod uses the operator's built-in
Barman support.

## Image

Both clusters run PostgreSQL 18 on Debian trixie. `cluster.imageName` pins
`ghcr.io/cloudnative-pg/postgresql:<version>-<flavour>-trixie` by digest; Renovate bumps the
minor and the digest and leaves the major alone. Prod runs the `system` flavour, which carries the
Barman Cloud binaries its backups use. Dev runs `minimal`, because the plugin brings its own.

## Secrets

The secrets in `cnpg-database`, sealed into `clusters/<cluster>/secrets/cnpg-database/` — see
[sealed-secrets/README.md](../sealed-secrets/README.md). Argo applies them; nothing here is
`kubectl apply`'d by hand.

| secret | keys |
| --- | --- |
| `postgres-superuser` | `username` (`postgres`), `password` |
| `postgres-admin-user` | `username`, `password` — owner of the `maxhq` database |
| `postgres-dex-user`, `postgres-olympics-user`, `postgres-squares-user` | `username`, `password` — the declared `dex`, `olympics`, and `squares` roles |
| `postgres-grafana-user` | `username` (`grafana`), `password` — not used in dev |
| `aws-s3-credentials` | `ACCESS_KEY_ID`, `ACCESS_SECRET_KEY` — the backup bucket's key, the same in both clusters |

Role secrets and `postgres-superuser` carry the `cnpg.io/reload` label, without which CloudNativePG misses a new role's secret or a changed password. Create new ones with `scripts/secrets.sh new <cluster> cnpg-database/<name> ... --type kubernetes.io/basic-auth --label cnpg.io/reload=true`.

## Connecting locally

Postgres has no route, NodePort, or LoadBalancer; reach it through an SSH tunnel to any node over
Tailscale. Nodes can reach ClusterIPs, and `postgres-cluster-rw` always points at the primary, so
a switchover doesn't strand the connection. In DataGrip (or any client with SSH tunnelling):

- **SSH**: host `dev-1` / `prod-1`, port 22, the cluster's SSH user and key from
  the `maxhq/infra/k3s`.
- **Database**: host is the service's ClusterIP, port 5432, database `squares`.

```bash
kubectl --context <cluster> -n cnpg-database get svc postgres-cluster-rw -o jsonpath='{.spec.clusterIP}'
```

## Grafana's read-only role (prod)

The `grafana` role is declared in `values-cluster.yaml`, but CloudNativePG doesn't manage grants. Run this once on the primary after the role exists

```bash
primary=$(kubectl --context prod -n cnpg-database get pod -l cnpg.io/instanceRole=primary -o name)
kubectl --context prod -n cnpg-database exec -i "$primary" -c postgres -- psql -d squares <<'EOF'
GRANT USAGE ON SCHEMA contests, games, accounts TO grafana;
GRANT SELECT ON ALL TABLES IN SCHEMA contests, games, accounts TO grafana;
ALTER DEFAULT PRIVILEGES FOR ROLE squares IN SCHEMA contests, games, accounts GRANT SELECT ON TABLES TO grafana;
EOF
```

## Recovery (prod)

Cluster modes are overlays added after `values-cluster.yaml` in the `valueFiles` of
[clusters/prod/infra/postgres-cluster.yaml](../../clusters/prod/infra/postgres-cluster.yaml):

1. Delete the `postgres-cluster` Cluster (recovery only runs when a cluster is created), add
   `values-cluster-recovery.yaml`, merge, and wait for every instance to be ready.
2. Remove the overlay so the cluster runs standalone with backups enabled again.

`values-cluster-hibernate.yaml` shuts the cluster down and keeps its volumes.
