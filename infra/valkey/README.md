# Valkey

Valkey for the squares services, from the [official chart](https://github.com/valkey-io/valkey-helm/tree/main/valkey):
three pods on separate nodes, three Sentinel pods for failover, and HAProxy pods that always forward to the current primary. Append-only persistence on `local-path-retain` volumes.

## Access

- Clients: `valkey-haproxy.valkey.svc:6379` (the proxy; writes always reach the primary)
- Sentinel: `valkey-sentinel.valkey.svc:26379`, master name `valkey`, password in the `sentinel` key of `valkey-users`
- Metrics: `valkey-metrics.valkey.svc:9121`

## Users

Two users, with passwords from the `valkey-users` SealedSecret in `clusters/<cluster>/secrets/valkey/` and permissions from `auth.aclUsers` in [`values.yaml`](values.yaml):

- `default`: its password is the `default` key. Replication and Sentinel use it.
- `squares`: limited to `squares:*` keys, with no dangerous commands. The squares services log in with the `squares` key.
