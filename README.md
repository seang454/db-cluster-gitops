# db-cluster-gitops

GitOps repo for user database cluster deployments.

## How it works
A8S (`dbaas-command`) writes two files per database, in one commit:

| File | Purpose |
|---|---|
| `db-cluster/clusters/<cluster>/<namespace>/<release>/values.yaml` | The values for that database |
| `apps/databases/<cluster>/<namespace>/<release>.yaml` | The Argo CD `Application` that releases it |

The root application syncs everything below `apps/`. Each database's `Application` is created in its target cluster's own namespace (`cluster-<uuid>`), where argocd-agent picks it up. It renders `databases/ha-cluster-database/db-cluster` from `a8s-blueprints` with `db-cluster/default/values.yaml` plus the database's own values.

Do not replace this with an `ApplicationSet`: it always creates Applications in its own namespace (`argocd`), where the agents never see them.

## One-time setup on the central Argo CD
```bash
kubectl apply -f apps/root-app.yaml
```

## Removing a database
Delete it in A8S. By hand, delete both files in the same commit.

These files contain database passwords, so keep this repository private.
