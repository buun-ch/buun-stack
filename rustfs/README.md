# RustFS

S3-compatible object storage written in Rust, deployed as an alternative to MinIO:

- **RustFS**: Apache-2.0, S3-compatible object storage server
- **Standalone mode**: single pod with one data PVC (`local-path`, RWO)
- **Root-credentials auth**: access key / secret key (no OIDC in this setup)
- **Web Console**: built-in browser UI for object/bucket management

> **Status:** RustFS is generally available (1.0.x). This module runs it in single-node standalone mode, so there is one pod, one data volume, and no redundancy.

## Prerequisites

- Kubernetes cluster (k3s)
- A working StorageClass on the cluster (`local-path` by default)
- External Secrets Operator (optional, for Vault integration)
- Vault (optional, for credential storage)

## Installation

```bash
just rustfs::install
```

You will be prompted for:

- **RustFS host (FQDN)**: e.g., `rustfs.example.com` (S3 API endpoint)
- **RustFS Console host (FQDN)**: e.g., `rustfs-console.example.com` (Web UI)

### What Gets Installed

- RustFS server in standalone mode (`deploymentType: deployment`, 1 replica)
- Root credentials in a Kubernetes Secret (and optionally Vault via ESO)
- Ingress for both the S3 API and the Console endpoints
- A persistent volume for data storage

The stack uses the community
[CloudPirates RustFS Helm Chart](https://artifacthub.io/packages/helm/cloudpirates-rustfs/rustfs)
(`oci://registry-1.docker.io/cloudpirates/rustfs`), which wraps the upstream
[RustFS](https://github.com/rustfs/rustfs) server image.

### Upgrades and the Recreate patch

To upgrade, run `just rustfs::install` again.

Every `install` generates a new root secret key, so afterwards you must update anything that uses the root credentials, such as a Lakekeeper warehouse created with them; users made by `create-user` keep their own keys and are not affected.

> **Upgrading from a beta release is one-way.** Run `just rustfs::backup` before the first `just rustfs::install` on 1.0.x. You cannot roll back to a beta release, and upstream's upgrade CI only tests upgrades from rc.5, 1.0.1, and 1.0.4, so upgrading from `1.0.0-beta.8` to `1.0.7` is untested upstream. No manual migration step is needed.

Chart versions 0.12 and later no longer set `strategy: Recreate` on the Deployment. With the default rolling update, the old and new pods would open the same RWO data volume at once. To prevent that, `install` does the following:

- Scales an existing `rustfs` Deployment to 0 and waits for its pod to be deleted
- Runs `helm upgrade --install` with server-side apply and `--force-conflicts`, so Helm takes `.spec.replicas` back from the scale-down step
- Patches the Deployment strategy back to `Recreate`

Expect a short downtime every time you run `install`. Running `helm upgrade` by hand skips these steps.

## Container Images

| Image  | Repository      | Default tag |
|--------|-----------------|-------------|
| Server | `rustfs/rustfs` | `1.0.7`     |

Pin a different tag with environment variables in `.env.local`:

```bash
RUSTFS_IMAGE_TAG       # default: 1.0.7
RUSTFS_CHART_VERSION   # default: 0.12.3
RUSTFS_STORAGE_SIZE    # default: 50Gi
```

## Authentication

This module deploys RustFS with static **access-key / secret-key** auth, without OIDC. Applications connect with static S3 credentials (the standard usage pattern). Give each service its own user (see [Service Users](#service-users)) and keep the root credentials for administration.

RustFS itself supports OIDC/STS (`AssumeRoleWithWebIdentity`, mapping JWT claims
to policy names), but the Helm chart does not expose it. OIDC is only needed for:

- Human SSO login to the **Web Console** via Keycloak, or
- Keyless app auth where a service exchanges an OIDC JWT for temporary credentials.

If those are needed later, inject the RustFS OIDC settings through
`config.extraEnvVars` in `rustfs-values.gomplate.yaml` and create a Keycloak
client (mirroring the `minio` module).

### Web Console login

Use **Key login** (not STS login):

- Access Key: `rustfsadmin`
- Secret Key: output of `just rustfs::root-secret-key`

STS login requires OIDC, which is not configured in this setup.

## Service Users

Create a user that can only access one bucket:

```bash
# Bucket name defaults to the user name
just rustfs::create-user my-service

# Or name the bucket explicitly
just rustfs::create-user my-service my-bucket
```

The bucket name must be 3 to 63 characters of lowercase letters, digits, `.`, and `-`, starting and ending with a letter or digit. If the user name doesn't qualify (for example, it contains `_`), pass a bucket name as the second argument.

### Requirements

- The RustFS CLI `rc`: install it with `brew install rustfs-cli`, or download a binary from the [releases page](https://github.com/rustfs/cli/releases)
- `RUSTFS_HOST` set in `.env.local`. The recipe connects to `https://${RUSTFS_HOST}`.

The recipe reads the root keys from the `rustfs` Secret and stores them only in a temporary `rc` config directory (`RC_CONFIG_DIR`) that is deleted on exit. It never writes to your own `rc` config.

### What gets created

- The bucket (an existing bucket is reused)
- A policy named `<user>-rw` that allows all S3 actions (`s3:*`) on that bucket only
- A user whose access key is the user name, with a random secret key and the policy attached

On RustFS 1.0.7, such a user can read and write its own bucket, while listing or writing another bucket is denied (`AccessDenied`).

### Where the credentials go

If External Secrets Operator is installed, the credentials are stored in Vault at `rustfs/users/<user>`:

| Key          | Value                                                           |
|--------------|-----------------------------------------------------------------|
| `access_key` | The user name                                                   |
| `secret_key` | The generated secret key                                        |
| `bucket`     | The bucket name                                                 |
| `endpoint`   | In-cluster S3 endpoint, `http://rustfs.<RUSTFS_NAMESPACE>:9000` |

Otherwise the recipe prints them to the terminal and does not store them anywhere, so save them right away.

### Re-issuing credentials

Running `create-user` for an existing user exits with an error and changes nothing, so a service's secret key is never replaced by accident. To issue new credentials, remove the user and its policy, then create the user again:

```bash
export RC_CONFIG_DIR=$(mktemp -d)
rc alias set rustfs-admin https://your-rustfs-host \
    "$(just rustfs::root-access-key)" \
    "$(just rustfs::root-secret-key)"
rc admin user rm rustfs-admin my-service
rc admin policy rm rustfs-admin my-service-rw
rm -rf "${RC_CONFIG_DIR}"
unset RC_CONFIG_DIR

just rustfs::create-user my-service
```

## Pod Security Standards

The `rustfs` namespace uses **restricted** Pod Security Standard enforcement.

```bash
pod-security.kubernetes.io/enforce=restricted
```

The chart renders `podSecurityContext` / `containerSecurityContext` verbatim, so
`seccompProfile: RuntimeDefault` is added in the values to satisfy restricted
enforcement. The chart's optional `setup` CLI pod runs with an empty
securityContext and would violate restricted — this module therefore does **not**
use the chart `setup` feature; buckets are created via the recipes below instead.

## Common Operations

```bash
# Credentials
just rustfs::root-access-key
just rustfs::root-secret-key

# Service user limited to one bucket
just rustfs::create-user my-service

# Buckets (S3 API via a local mc against a port-forward)
just rustfs::create-bucket my-bucket
just rustfs::list-buckets

# Public access (bucket policy via mc anonymous)
just rustfs::set-public-download my-bucket/public
just rustfs::show-public-access my-bucket
just rustfs::remove-public-access my-bucket/public

# Backup / restore (mc mirror)
just rustfs::backup
just rustfs::restore
```

`backup` and `restore` copy one object at a time (`RUSTFS_MIRROR_WORKERS`, default `1`). Parallel reads of large objects can push the RustFS pod past its memory limit and get it OOM-killed, which `mc` reports as `unexpected EOF`. Raise the value only if the pod has memory to spare.

## MinIO Client (mc) Setup

RustFS is S3-compatible, so the MinIO Client (`mc`) works for standard S3 operations (bucket policies included). To manage users and policies, use `create-user` or `rc admin` instead of `mc admin` (see [Notes](#notes)).

### Install mc

```bash
# macOS
brew install minio-mc

# Linux
curl https://dl.min.io/client/mc/release/linux-amd64/mc --create-dirs -o $HOME/bin/mc
chmod +x $HOME/bin/mc
```

### Configure mc Alias

#### For Regular Users (Recommended)

Do not use the root credentials for day-to-day work. For services, the preferred way is `just rustfs::create-user`, which creates a user limited to one bucket (see [Service Users](#service-users)). For personal use, you can create an access key in the RustFS Web Console:

1. **Login to RustFS Console**: Navigate to `https://your-rustfs-console-host/`
2. **Authenticate with Key login**: use `rustfsadmin` and the output of
   `just rustfs::root-secret-key` (see [Web Console login](#web-console-login))
3. **Create Access Key**:
   - Go to **Access Keys** and click **Create access key**
   - Copy the **Access Key** and **Secret Key** (shown only once!)
   - Optionally restrict the key to specific buckets
   - Save these credentials securely

4. **Configure mc alias**:

```bash
mc alias set myrustfs https://your-rustfs-host <ACCESS_KEY> <SECRET_KEY>
```

`your-rustfs-host` is the `RUSTFS_HOST` value in `.env.local` (the S3 API
endpoint, not the Console host).

**Note**: Access Keys created via the Console are not stored anywhere by the
system. Save them immediately when created.

#### Root Credentials (Admin Only)

The Just recipes in this module (`create-bucket`, `set-public-download`, ...)
use the root credentials internally over a port-forward. If you need the same
for a one-off admin task:

```bash
# Terminal 1
kubectl -n rustfs port-forward svc/rustfs 19100:9000

# Terminal 2
mc alias set rustfs-admin http://localhost:19100 \
    "$(just rustfs::root-access-key)" \
    "$(just rustfs::root-secret-key)"
```

Remove the alias when done (`mc alias remove rustfs-admin`).

### Common mc Commands

```bash
# List buckets
mc ls myrustfs

# Create bucket
mc mb myrustfs/mybucket

# Upload file
mc cp myfile.txt myrustfs/mybucket/

# Download file
mc cp myrustfs/mybucket/myfile.txt ./

# Remove file
mc rm myrustfs/mybucket/myfile.txt

# List files in bucket
mc ls myrustfs/mybucket

# Copy directory recursively
mc cp --recursive mydir/ myrustfs/mybucket/mydir/

# Mirror local directory to bucket
mc mirror localdir/ myrustfs/mybucket/
```

## Public Access

RustFS supports S3 bucket policies, so anonymous (public) read access can be
granted to a bucket or a prefix for serving static content such as thumbnails
or images.

### Set Public Download Access

Enable public read access for a bucket or prefix:

```bash
# Set public access for entire bucket
just rustfs::set-public-download mybucket

# Set public access for specific prefix only
just rustfs::set-public-download mybucket/public
```

After setting public access, objects can be fetched without authentication
through the S3 API Ingress:

```text
https://your-rustfs-host/mybucket/public/image.png
```

No Ingress change is required — the S3 API is already exposed at the root path
of `RUSTFS_HOST`.

### Check Public Access Status

View current anonymous access policy:

```bash
just rustfs::show-public-access mybucket
```

Possible values:

- `none`: No anonymous access (default)
- `download`: Public read access
- `upload`: Public write access
- `public`: Public read and write access
- `custom`: Custom policy applied

### Remove Public Access

Revoke anonymous access:

```bash
just rustfs::remove-public-access mybucket/public
```

### Using mc Commands

The recipes above run `mc anonymous` against a port-forward. With an alias
configured as in [MinIO Client (mc) Setup](#minio-client-mc-setup) you can also
run it directly:

```bash
# Set public download (read-only)
mc anonymous set download myrustfs/mybucket/public

# Set public upload (write-only)
mc anonymous set upload myrustfs/mybucket/uploads

# Set full public access (read and write)
mc anonymous set public myrustfs/mybucket

# Remove public access
mc anonymous set none myrustfs/mybucket

# Check current policy
mc anonymous get myrustfs/mybucket

# Show the effective policy as JSON
mc anonymous get-json myrustfs/mybucket

# Apply a custom bucket policy (e.g. s3:GetObject only, no listing)
mc anonymous set-json policy.json myrustfs/mybucket
```

### Presigned URLs (Temporary Access)

For temporary access to private objects, use presigned URLs instead of making
the bucket public:

```bash
# Generate a download URL valid for 7 days
mc share download myrustfs/mybucket/private-file.pdf --expire=168h

# Generate an upload URL valid for 1 hour
mc share upload myrustfs/mybucket/uploads/ --expire=1h
```

> **Note**: Anonymous access policies are per-bucket settings stored in RustFS
> and are **not** included in `just rustfs::backup`. Re-apply them with
> `just rustfs::set-public-download` after a `just rustfs::restore` on a rebuilt
> cluster.

## Notes

- **`mc` works for standard S3 operations** (mb / ls / cp / mirror / rm), which is what the bucket, public access, and backup recipes use. For users and policies, don't use `mc admin` (it targets MinIO's admin API). Use [`just rustfs::create-user`](#service-users) or `rc admin ...`.
- **TLS / `config.tlsPath`**: the backend runs plain HTTP and TLS is terminated at the traefik ingress, so `config.tlsPath` is set to `""`. RustFS exits at startup if `RUSTFS_TLS_PATH` is non-empty but no server certificates are present (`TLS ... but no server certificates were found`), so do not point it at an (empty) directory.
- First-boot logs show benign warnings while RustFS formats the empty data volume
  (`unformatted disk`, `config not found, start to init`, `/logs` permission →
  stdout fallback). These are expected and not errors.
- **Design decisions**: the reasons behind the Recreate patch in `install`, the use of `rc` over the S3 ingress in `create-user`, the temporary rc config for root keys, and the refusal to re-run for an existing user, along with the alternatives that were rejected, are recorded in [docs/design-decisions.md](../docs/design-decisions.md).

## Uninstall

```bash
just rustfs::uninstall
```
