# HelixDB

HelixDB is a database for graph, vector, and full-text search. This module runs it as a single pod that keeps the database in S3-compatible object storage (RustFS or MinIO) and uses a local volume as a disk cache. It is deployed with the chart in `charts/helixdb` (image `ghcr.io/helixdb/helixdb:v0.0.22`).

> **Important:** The open source edition has no authentication or TLS, and no per-application isolation such as separate databases or namespaces: one instance holds a single graph, and any client that can reach it can read and write all of it. The module therefore exposes it inside the cluster only, with no Ingress, and restricts which namespaces can connect. See [Access Control](#access-control) before you share an instance between applications.

The reasons behind these choices are in the [HelixDB section of the design decisions](../docs/design-decisions.md#helixdb).

## Table of Contents

- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Installation](#installation)
- [Access Control](#access-control)
- [Connecting](#connecting)
- [Storage](#storage)
- [Credentials](#credentials)
- [Resources](#resources)
- [Verification](#verification)
- [Uninstall](#uninstall)
- [Limitations](#limitations)

## Prerequisites

- Kubernetes cluster (k3s) with a working StorageClass (`local-path` by default)
- [RustFS](../rustfs/README.md) (default) or [MinIO](../minio/README.md), already installed
- For RustFS: the RustFS CLI `rc` on your machine (`brew install rustfs-cli`) and `RUSTFS_HOST` set in `.env.local`
- External Secrets Operator and Vault (optional)

## Configuration

Set these in `.env.local` to override the defaults.

| Variable                     | Default            | Description                                  |
| ---------------------------- | ------------------ | -------------------------------------------- |
| `HELIXDB_NAMESPACE`          | `helixdb`          | Kubernetes namespace                         |
| `HELIXDB_S3_BACKEND`         | `rustfs`           | Object storage backend: `rustfs` or `minio`  |
| `HELIXDB_BUCKET`             | `helixdb`          | Bucket that holds the database               |
| `HELIXDB_S3_USER`            | `helixdb`          | S3 user created for HelixDB                  |
| `HELIXDB_CACHE_SIZE`         | `20Gi`             | Size of the cache PVC                        |
| `HELIXDB_CACHE_BYTES`        | `16106127360`      | Disk cache budget in bytes (15Gi)            |
| `RUSTFS_NAMESPACE`           | `rustfs`           | Namespace of RustFS                          |
| `MINIO_NAMESPACE`            | `minio`            | Namespace of MinIO                           |
| `EXTERNAL_SECRETS_NAMESPACE` | `external-secrets` | Namespace of External Secrets Operator       |
| `K8S_VAULT_NAMESPACE`        | `vault`            | Namespace of Vault                           |

Keep `HELIXDB_CACHE_BYTES` below `HELIXDB_CACHE_SIZE`. Choose the PVC size before the first install: Kubernetes does not allow a StatefulSet's volume claim template to change, so a later `upgrade` with a different `HELIXDB_CACHE_SIZE` fails.

### Telemetry

HelixDB sends usage telemetry by default. The module turns it off by setting `HELIX_TELEMETRY_LEVEL=off` through `extraEnv` in `helixdb-values.gomplate.yaml`.

## Installation

```bash
just helixdb::install
```

This will:

- Create the `helixdb` namespace with Pod Security Standards set to `restricted`
- Run `just helixdb::setup-storage` to create the S3 user, the bucket, and the Secret `helixdb-s3`
- Install the Helm chart (StatefulSet `helixdb`, Services `helixdb` and `helixdb-headless`, a ServiceAccount, and a NetworkPolicy)

To apply configuration changes later, run `just helixdb::upgrade`. It renders the values again and upgrades the release without touching the S3 user or the Secret.

### What setup-storage does

With External Secrets Operator installed:

- Looks for the user's credentials in Vault, at `rustfs/users/helixdb` (RustFS) or `helixdb/minio` (MinIO)
- If they are not there, creates the user and bucket with `just rustfs::create-user` or `just minio::create-user`, which stores the credentials in Vault
- Applies an ExternalSecret that syncs them into the Secret `helixdb-s3`, and waits for it to become ready

Without External Secrets Operator:

- If the Secret `helixdb-s3` exists, does nothing more
- Otherwise creates the user and bucket, which prints the secret key, asks you to paste that key, and creates the Secret

Running it again skips user creation.

### If setup-storage fails halfway

Without External Secrets Operator, if you abort the secret key prompt, the user exists but the Secret `helixdb-s3` does not. On RustFS, a rerun fails because `create-user` refuses to touch an existing user. Remove the user and its policy first (see [Removing the user and bucket](#removing-the-user-and-bucket) for how to set up the `rc` alias), then run it again:

```bash
rc admin user rm <alias> helixdb
rc admin policy rm <alias> helixdb-rw
just helixdb::setup-storage
```

With External Secrets Operator, if `setup-storage` cannot read the credentials from Vault but the user already exists, it stops with an error and keeps the user's secret key. On MinIO, `setup-storage` checks for the user before it calls `minio::create-user`. On RustFS, `rustfs::create-user` refuses an existing user.

If Vault is unreachable, fix that and run `just helixdb::setup-storage` again. If the credentials are no longer in Vault, remove the user first. For RustFS, use the `rc` commands above. For MinIO:

```bash
kubectl -n minio exec deploy/minio -- sh -c \
    "mc alias set local http://localhost:9000 '$(just minio::root-username)' '$(just minio::root-password)' && mc admin user remove local helixdb"
just helixdb::setup-storage
```

The new user gets a new secret key. If the pod is already running, restart it once the Secret has synced:

```bash
kubectl rollout restart statefulset/helixdb -n helixdb
```

## Access Control

HelixDB accepts any request that reaches it. A NetworkPolicy, enforced by the controller built into k3s, limits ingress on port 8080 to:

- Pods in the `helixdb` namespace (always allowed)
- Pods in namespaces labeled `buun.channel/helixdb-access=true`

Manage the label with these recipes:

```bash
just helixdb::allow-namespace <namespace>
just helixdb::deny-namespace <namespace>
just helixdb::list-allowed-namespaces
```

Every pod in an allowed namespace can read and write all data.

### No per-application isolation

HelixDB has no databases, schemas, or namespaces inside an instance, and the HTTP API takes no database selector. Every application connected to the same instance shares one graph. The tenant databases in the HelixDB documentation belong to Helix Cloud, whose gateway selects the database from a request header; the open source server has no such gateway.

There are two ways to keep applications apart:

- Run one instance per application. Each instance has its own data and its own NetworkPolicy, so this is the only way to control access per application. Instances can share a bucket if each uses its own prefix (`storage.s3.dbPath` in the chart). The module installs a single instance in `HELIXDB_NAMESPACE`, so a second one needs its own namespace and values.
- Share one instance and tag the data. Put a property such as `tenant_id` on every node and edge, create an equality index on it, and filter every query by it. Vector and text indexes can be partitioned by a tenant property. Only the application enforces this separation, and any client that can connect can still read and write every tenant's data.

## Connecting

From a pod in an allowed namespace, use:

```text
http://helixdb.helixdb.svc.cluster.local:8080
```

| Endpoint          | Query type      |
| ----------------- | --------------- |
| `POST /v2/query`  | Operation tree  |
| `POST /v2/cypher` | Cypher          |
| `POST /v2/sql`    | SQL             |

There is no schema deploy step; you can send queries as soon as the pod is ready. For example:

```bash
curl -sS http://helixdb.helixdb.svc.cluster.local:8080/v2/cypher \
    -H 'Content-Type: application/json' \
    --data '{"query":"CREATE (n:Person {name: $name}) RETURN n.name AS name","parameters":{"name":"Alice"}}'
```

From your own machine, forward the port and use `http://localhost:8080`:

```bash
kubectl port-forward svc/helixdb -n helixdb 8080:8080
```

## Storage

| What     | Where                                                      |
| -------- | ---------------------------------------------------------- |
| Database | Bucket `helixdb`, prefix `db/`                             |
| Cache    | PVC `cache-helixdb-0`, mounted at `/var/cache/helix`       |

The PVC holds only a cache; the bucket has the data.

### Single writer

Only one HelixDB process may write to a database, so the chart fixes the StatefulSet at one replica. A StatefulSet also deletes the old pod before it creates the replacement, so two pods never run at once during an upgrade. Expect a short downtime on each restart. Do not scale it up.

HelixDB fences off a second writer with S3 conditional writes. RustFS 1.0.7 and MinIO were both verified to honor them (`If-None-Match` and `If-Match` requests that should fail return 412). See the [design decisions](../docs/design-decisions.md#helixdb) for the reasoning.

### Switching the backend

Changing `HELIXDB_S3_BACKEND` points HelixDB at another object store, so it starts with an empty database. Nothing is copied, and the old data stays in the old bucket.

With External Secrets Operator, `setup-storage` notices that the Vault path has changed and recreates the ExternalSecret `helixdb-s3`, then waits for the Secret to sync with the new backend's credentials.

Without External Secrets Operator, also delete the old Secret before reinstalling. Otherwise `setup-storage` keeps it, with the old backend's credentials:

```bash
kubectl delete secret helixdb-s3 -n helixdb
just helixdb::install
```

## Credentials

HelixDB has its own S3 user. The Secret `helixdb-s3` holds that user's credentials as `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.

The user's permissions depend on the backend:

- On RustFS, a policy named `helixdb-rw` limits it to the `helixdb` bucket.
- On MinIO, `minio::create-user` attaches the built-in `readwrite` policy, which grants access to **all buckets**.

The pod reads the credentials only at startup. After rotating them, wait until the Secret has the new values, then run:

```bash
kubectl rollout restart statefulset/helixdb -n helixdb
```

## Resources

The chart starts with these values:

|        | Request | Limit |
| ------ | ------- | ----- |
| CPU    | `100m`  | `2`   |
| Memory | `512Mi` | `2Gi` |

They are initial estimates. Tune them against Goldilocks recommendations once HelixDB has seen real load, as described in [Resource Management](../docs/resource-management.md). The values are under `resources` in `charts/helixdb/values.yaml`; override them in `helixdb-values.gomplate.yaml`.

## Verification

Run these after installing. They assume the default names.

### Pod and read/write test

```bash
kubectl get pod -n helixdb          # helixdb-0 should be Ready
just helixdb::test
```

`test` starts a temporary pod, writes a node labeled `HelixdbSmokeTest`, and reads it back. The node is kept.

### Data survives a pod restart

```bash
kubectl delete pod helixdb-0 -n helixdb
kubectl rollout status statefulset/helixdb -n helixdb
kubectl port-forward svc/helixdb -n helixdb 8080:8080
```

In another terminal, read the node written by the test:

```bash
curl -sS http://localhost:8080/v2/cypher \
    -H 'Content-Type: application/json' \
    --data '{"query":"MATCH (n:HelixdbSmokeTest) RETURN n.marker AS marker","parameters":{}}'
```

### Objects in the bucket

For RustFS:

```bash
export RC_CONFIG_DIR=$(mktemp -d)
rc alias set rustfs-admin https://your-rustfs-host \
    "$(just rustfs::root-access-key)" \
    "$(just rustfs::root-secret-key)"
rc object list --recursive rustfs-admin/helixdb/db/
rm -rf "${RC_CONFIG_DIR}"
unset RC_CONFIG_DIR
```

For MinIO:

```bash
kubectl -n minio exec deploy/minio -- sh -c \
    "mc alias set local http://localhost:9000 '$(just minio::root-username)' '$(just minio::root-password)' && mc ls --recursive local/helixdb/db/"
```

### setup-storage can run again

```bash
just helixdb::setup-storage
just helixdb::setup-storage
```

The second run should skip user creation and finish without errors.

### NetworkPolicy

From a namespace without the access label (`default` here), the request should time out:

```bash
kubectl run helixdb-curl -n default --rm -i --restart=Never \
    --image=curlimages/curl:8.11.1 --command -- \
    curl -m 5 http://helixdb.helixdb:8080/readyz
```

Allow the namespace and run the same command again; this time it should succeed. Then remove the label:

```bash
just helixdb::allow-namespace default
kubectl run helixdb-curl -n default --rm -i --restart=Never \
    --image=curlimages/curl:8.11.1 --command -- \
    curl -m 5 http://helixdb.helixdb:8080/readyz
just helixdb::deny-namespace default
```

### MinIO backend

Set `HELIXDB_S3_BACKEND=minio` in `.env.local` and repeat the steps above (see [Switching the backend](#switching-the-backend) first).

## Uninstall

```bash
just helixdb::uninstall
```

This removes the Helm release and keeps the PVC `cache-helixdb-0`, the Secret `helixdb-s3`, the S3 user, and the bucket.

To delete the namespace as well:

```bash
just helixdb::delete-namespace
```

> **Warning:** `delete-namespace` does not ask for confirmation. It removes the cache PVC and the Secret immediately.

Without External Secrets Operator, the Secret was the cluster's only copy of the secret key. Before reinstalling on RustFS, remove the user and its policy as shown below.

### Removing the user and bucket

Deleting the bucket permanently deletes the database.

For RustFS:

```bash
export RC_CONFIG_DIR=$(mktemp -d)
rc alias set rustfs-admin https://your-rustfs-host \
    "$(just rustfs::root-access-key)" \
    "$(just rustfs::root-secret-key)"
rc admin user rm rustfs-admin helixdb
rc admin policy rm rustfs-admin helixdb-rw
rc bucket remove --force rustfs-admin/helixdb
rm -rf "${RC_CONFIG_DIR}"
unset RC_CONFIG_DIR
```

For MinIO:

```bash
kubectl -n minio exec deploy/minio -- sh -c \
    "mc alias set local http://localhost:9000 '$(just minio::root-username)' '$(just minio::root-password)' && mc admin user remove local helixdb && mc rb --force local/helixdb"
```

If you use External Secrets Operator, also delete the credentials from Vault. If they remain, the next `setup-storage` assumes the user still exists.

```bash
just vault::delete rustfs/users/helixdb    # RustFS
just vault::delete helixdb/minio           # MinIO
```

## Limitations

- No authentication or TLS; the NetworkPolicy is the only access control
- No per-application isolation; all clients share one graph (see [No per-application isolation](#no-per-application-isolation))
- A single replica, so there is no high availability
- No metrics endpoint, so there is no Prometheus ServiceMonitor
