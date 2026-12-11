# Design Decisions

Decisions whose reasons, costs, or rejected alternatives cannot be read from the code. One entry per decision.

## RustFS: keep the Recreate strategy by scaling to 0 before helm and patching after

Decision: `just rustfs::install` scales the `rustfs` Deployment to 0 and waits for its pods to be deleted before `helm upgrade --install`. After helm, it patches the Deployment strategy to `Recreate` with `rollingUpdate: null`.
Reason: CloudPirates RustFS chart 0.12.x removed `strategy: Recreate` from the Deployment and has no value to set it. With RollingUpdate, the old and new pods would open the same RWO local-path PVC (the same data directory) at once. The next helm run may reset the strategy, but `install` always runs scale-to-0 → helm → patch, so that does not matter. The cost is a short downtime on every `install`.
Rejected: a helm `--post-renderer` that injects the strategy, which is a heavier mechanism than anything else in the module; switching to a StatefulSet, which renames the PVC and needs a data migration.
