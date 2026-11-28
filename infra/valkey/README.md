# Valkey

Valkey for the squares services, from the [official chart](https://github.com/valkey-io/valkey-helm/tree/main/valkey):
three Valkey pods on separate nodes, three Sentinel pods for failover, and HAProxy pods (three, two on dev) that always forward to the current primary. Append-only persistence on `local-path-retain` volumes.

## Access

- Clients: `valkey-haproxy.valkey.svc:6379` (the proxy; writes always reach the primary)
- Sentinel: `valkey-sentinel.valkey.svc:26379`, master name `valkey`, password in the `sentinel` key of `valkey-users`
- Metrics: `valkey-metrics.valkey.svc:9121`

`valkey.valkey.svc` and `valkey-read.valkey.svc` balance over every pod, replicas included, so nothing writes through them.

## Users

Passwords come from the `valkey-users` SealedSecret in `clusters/<cluster>/secrets/valkey/`, one key per user. Permissions are `auth.aclUsers` in [`values.yaml`](values.yaml):

- `default`: full access. Replication, Sentinel, the HAProxy health check, and the metrics exporter use it.
- `squares`: limited to `squares:*` keys, with no dangerous commands. The squares services log in with it.

Each pod rebuilds its ACL file from these when it starts, so a changed password or permission needs a pod restart, and a user added with `ACL SETUSER` does not survive one.

## Prod

Prod runs the [CloudPirates chart](https://github.com/CloudPirates-io/helm-charts/tree/main/charts/valkey) through [`kustomization.yaml`](kustomization.yaml) with [`values-cloudpirates.yaml`](values-cloudpirates.yaml), where the chart version lives too:

- Clients use `valkey-master.valkey.svc:6379`; Sentinel and the proxy are sidecars in each Valkey pod.
- The `squares` ACL line is `users.conf` in the `valkey-acl` secret. The chart can't mount extra volumes, so the kustomization patches that mount into the StatefulSet.
