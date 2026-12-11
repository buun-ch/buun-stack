# Design Decisions

Decisions whose reasons, costs, or rejected alternatives cannot be read from the code. One entry per decision.

## RustFS: keep the Recreate strategy by scaling to 0 before helm and patching after

Decision: `just rustfs::install` scales the `rustfs` Deployment to 0 and waits for its pods to be deleted before `helm upgrade --install`. After helm, it patches the Deployment strategy to `Recreate` with `rollingUpdate: null`.
Reason: CloudPirates RustFS chart 0.12.x removed `strategy: Recreate` from the Deployment and has no value to set it. With RollingUpdate, the old and new pods would open the same RWO local-path PVC (the same data directory) at once. The next helm run may reset the strategy, but `install` always runs scale-to-0 → helm → patch, so that does not matter. The cost is a short downtime on every `install`.
Rejected: a helm `--post-renderer` that injects the strategy, which is a heavier mechanism than anything else in the module; switching to a StatefulSet, which renames the PVC and needs a data migration.

## RustFS: run the install-time helm upgrade with `--server-side=true --force-conflicts`

Decision: `just rustfs::install` runs `helm upgrade --install rustfs` with `--server-side=true --force-conflicts`.
Reason: the release is managed with Helm 4 server-side apply, and the scale-to-0 step makes `kubectl` the owner of `.spec.replicas`. Without `--force-conflicts`, helm's apply of `replicas: 1` fails with a field-manager conflict, and the recipe stops with RustFS at 0 replicas before the Recreate patch. Helm rejects `--force-conflicts` unless server-side apply is on, so the recipe pins `--server-side=true` instead of relying on `auto`.
Rejected: leaving `--server-side` at `auto`, which depends on how the previous release was installed and makes `--force-conflicts` fail on a client-side release.

## RustFS: create service users with `rc` over the public S3 endpoint

Decision: `just rustfs::create-user` drives the RustFS CLI `rc` against `https://${RUSTFS_HOST}` with the root keys, creating a bucket, a `<user>-rw` policy limited to that bucket, and the user.
Reason: `rc` is RustFS's own client, so admin API compatibility is not in question. The S3 ingress is already exposed and reachable through Cloudflare, and the root keys travel over TLS.
Rejected: local `mc` through a port-forward, because `mc admin` compatibility with the RustFS admin API is unverified (the other recipes keep `mc` for plain S3 calls only); the chart's `setup.users`, because passwords would sit in Helm values and the release, and every new user would need a `helm upgrade`.

## RustFS: keep root keys in a temporary rc config directory

Decision: `create-user` points `RC_CONFIG_DIR` at a fresh `mktemp -d` directory, sets the root alias there, and removes the directory on exit.
Reason: the root keys are never written to the operator's own rc config, even when the recipe fails midway, so no cleanup step can be skipped.
Rejected: creating the alias in the default rc config and running `rc alias remove` from a trap, which leaves the keys behind whenever the trap does not run.

## RustFS: refuse to re-run `create-user` for an existing user

Decision: if `rc admin user info` finds the user (exit 0), the recipe exits non-zero and changes nothing; exit 5 (not found) continues; any other exit code fails.
Reason: re-issuing silently would change the secret and break the service that already uses it. Key rotation is out of scope; the error message names `rc admin user rm` for a deliberate re-issue.
Rejected: overwriting the secret on re-run.
