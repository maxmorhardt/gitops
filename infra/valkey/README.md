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

## Failover and recovery

Nothing here is backed up, because everything in Valkey is rebuilt or expires: caches, idempotency keys, the live event streams, and token revocations, which `squares-accounts` syncs back when it starts.

- **Failover:** Sentinel promotes a replica once the primary has not answered for 5 seconds, and a pod that is shut down hands over first. Clients on the proxy see a couple of seconds of failed writes, then reconnect.
- **Which pod is the primary:**

  ```bash
  kubectl -n valkey exec valkey-sentinel-0 -- sh -c \
    'REDISCLI_AUTH="$(cat /sentinel-auth/password)" valkey-cli -p 26379 --user sentinel sentinel get-master-addr-by-name valkey'
  ```

  Ending the command with `sentinel failover valkey` moves the primary to another pod.
- **A pod stuck on a lost node or a broken volume:** volumes are pinned to their node. Delete the claim and the pod; the pod comes back on a new volume as a replica and copies the data from the primary. The old volume is retained (see [storage](../storage/README.md)).

  ```bash
  kubectl -n valkey delete pvc valkey-data-valkey-<n> --wait=false
  kubectl -n valkey delete pod valkey-<n>
  ```

- **Every pod down at once:** the pods come back with the same primary and the data on their volumes.

## Prod

Prod runs the [CloudPirates chart](https://github.com/CloudPirates-io/helm-charts/tree/main/charts/valkey) through [`kustomization.yaml`](kustomization.yaml) with [`values-cloudpirates.yaml`](values-cloudpirates.yaml), where the chart version lives too:

- Clients use `valkey-master.valkey.svc:6379`; Sentinel and the proxy are sidecars in each Valkey pod.
- The `squares` ACL line is `users.conf` in the `valkey-acl` secret. The chart can't mount extra volumes, so the kustomization patches that mount into the StatefulSet.
