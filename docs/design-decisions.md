# Design Decisions

Only what the code, its comments, and the module READMEs do not tell you: why a choice was made and what was rejected.

## Helm

### Force conflicts when a recipe changes a Helm-owned field before upgrading

Helm 4 applies releases server-side. If a recipe changes a field Helm owns before `helm upgrade` (for example, `kubectl scale` takes over `.spec.replicas`), the upgrade fails with a field-manager conflict. Run that upgrade with `--server-side=true --force-conflicts`. Pin `true` instead of `auto`: Helm rejects `--force-conflicts` without server-side apply, and `auto` follows whatever method the previous release used.

## RustFS

### Why `install` patches the strategy back to Recreate itself

Two alternatives were rejected. A helm `--post-renderer` is heavier than anything else in the module, and a StatefulSet renames the PVC and forces a data migration.

### `create-user` does not use the chart's `setup.users`

Passwords would sit in Helm values and the release, and every new user would need a `helm upgrade`.

### The 1Gi memory limit is provisional

512Mi was OOM-killed while `mc mirror` read several large objects in parallel. 1Gi was picked without a Goldilocks recommendation, because the namespace was not labeled for Goldilocks. Revisit it once a recommendation exists.

## HelixDB

### A repo-local chart instead of the community chart

There is no official chart. The community chart (`SamuelLHuber/helix-db-helm-chart`) targets the old `ghcr.io/helixdb/enterprise-dev` image and the `/v1/query` API, which do not match current HelixDB.

### RustFS is the default backend because it honors conditional writes

HelixDB fences a second writer through SlateDB's S3 conditional writes (`If-None-Match: *` and `If-Match`). Before choosing the default, both RustFS `1.0.7` and MinIO were checked: a repeated `If-None-Match: *` put and an `If-Match` put with a wrong ETag both returned `412 PreconditionFailed`, and an `If-Match` put with the correct ETag succeeded. Re-run that check after upgrading either backend; without it, two writers can open the same database.

### Access is limited by NetworkPolicy, not by an auth proxy

HelixDB OSS has no authentication or TLS. A sidecar proxy that checks bearer tokens was rejected: it needs token issuing, Vault storage, and distribution to clients, which is too much for an in-cluster-only service. The cost is that any pod in an allowed namespace, and any pod in the `helixdb` namespace, can read and write.

### `setup-storage` checks for an existing MinIO user itself

`minio::create-user` regenerates the password of an existing user, so a failed Vault read must not fall through to it while HelixDB is running. Making `minio::create-user` refuse existing users was left out of this change because other modules call it. RustFS needs no check: its `create-user` already refuses an existing user.

### The ExternalSecret is recreated when the Vault path changes

After a backend switch, the re-applied ExternalSecret keeps the `Ready` condition from its previous sync, so `kubectl wait` returns before the Secret holds the new credentials. Deleting it first makes the wait cover the new sync.
