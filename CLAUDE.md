# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

buun-stack is a Kubernetes development stack for self-hosted environments with enterprise-grade components (k3s, Vault, Keycloak, PostgreSQL) orchestrated through Just task runner recipes.

## Essential Commands

### Development Setup

```bash
mise install           # Install all required tools
just env::setup        # Interactive environment configuration
just                   # Show all available commands
```

### Just Task Runner Usage

- **Module Structure**: Justfiles are organized by modules (e.g., `just keycloak::admin-password`)
- **List All Recipes**: Run `just` to display all available recipes across modules
- **Module-Specific Help**: Run `just <module>` (e.g., `just keycloak`) to show recipes for that module
- **Execution Location**: Run all recipes from the top directory (buun-stack root)
- **Recipe Parameters**: Recipe parameters are passed as **positional arguments**, not named arguments

**Parameter Passing Examples:**

```bash
# CORRECT: Positional arguments
just postgres::create-user-and-db superset superset "password123"

# INCORRECT: Named arguments (will not work)
just postgres::create-user-and-db username=superset db_name=superset password="password123"

# Recipe definition (for reference)
create-user-and-db username='' db_name='' password='':
    just create-db "{{ db_name }}"
    just create-user "{{ username }}" "{{ password }}"
```

**Important Notes:**

- Parameters must be passed in the exact order they appear in the recipe definition
- Named parameter syntax in the recipe definition is only for documentation
- Always quote parameters that contain special characters or spaces

### Core Installation Sequence

```bash
just k8s::install              # Deploy k3s cluster
just vault::install            # Secrets management
just postgres::install         # Database cluster
just keycloak::install         # Identity provider
just keycloak::create-realm    # Initialize realm
just vault::setup-oidc-auth    # Configure Vault OIDC
just k8s::setup-oidc-auth      # Enable k8s OIDC auth
```

### Observability Stack Installation (Optional)

```bash
just prometheus::install       # Install kube-prometheus-stack (Prometheus + Grafana + Alertmanager)
just prometheus::setup-oidc    # Configure Grafana OIDC with Keycloak
just loki::install             # Log aggregation (Loki)
just tempo::install            # Distributed tracing (Tempo)
```

### Common Operations

```bash
# User management
just keycloak::create-user                    # Interactive user creation
just keycloak::add-user-to-group <user> <group>

# Secret management
just vault::put <path> <key>=<value>          # Store secret (OIDC auth)
just vault::get <path> <field>                # Retrieve secret

# Database
just postgres::create-db <name>               # Create database
just postgres::psql                           # PostgreSQL shell

# Observability
just prometheus::grafana-password             # Get Grafana admin password
just keycloak::add-user-to-group <user> grafana-admins  # Grant Grafana admin access

# Testing/validation
kubectl --context <host>-oidc get nodes       # Test OIDC auth
```

## Architecture & Key Patterns

### Module Organization

- **Justfiles**: Each module has its own justfile with focused recipes
- **TypeScript Scripts**: `/keycloak/scripts/` contains Keycloak Admin API automation
- **Templates**: `*.gomplate.yaml` files use environment variables from `.env.local`
- **Custom Extensions**: `custom.just` can be created for additional workflows

### In-Cluster Service Access (Telepresence)

Recipes that reach a service via its in-cluster DNS name (`*.svc.cluster.local`) require an active `telepresence connect` from the local machine. Any such recipe MUST call `just utils::check-telepresence` as its first step (right after `set -euo pipefail`) so it fails fast with a clear message instead of an opaque `curl` "could not resolve host" error.

```just
my-recipe:
    #!/bin/bash
    set -euo pipefail
    just utils::check-telepresence
    curl -s "http://myservice.${MY_NAMESPACE}.svc.cluster.local:8080/..."
```

- The shared implementation lives in `utils/justfile` (`check-telepresence`). Do NOT re-implement it per module; always call `just utils::check-telepresence`.
- It greps for `Traffic Manager: Connected` in `telepresence status` output — `telepresence status` exits 0 even when disconnected, so the exit code alone is not a reliable check.

### Resource Management

All components should have appropriate resource requests and limits configured. See [docs/resource-management.md](docs/resource-management.md) for:

- QoS class selection (Guaranteed vs Burstable)
- Using Goldilocks/VPA for recommendations
- Configuration guidelines and examples
- **Important**: Never set resources below Goldilocks recommendations; always round up to clean values

### Pod Security Standards

All components should be configured with Pod Security Standards set to **restricted** level whenever possible. This ensures the highest level of security by enforcing:

- `runAsNonRoot: true` - Prevents containers from running as root
- `allowPrivilegeEscalation: false` - Blocks privilege escalation
- `seccompProfile.type: RuntimeDefault` - Enables seccomp filtering
- `capabilities.drop: [ALL]` - Drops all Linux capabilities
- `readOnlyRootFilesystem: false` - May be required for applications that need to write temporary files

Only fall back to **baseline** level if the application specifically requires additional privileges. Document the reason when using baseline instead of restricted.

### Gomplate Template Pattern

**Environment Variable Management:**

- Justfile manages environment variables and their default values at the top using `export VAR := env("VAR", "default")`
- Gomplate templates access variables using `{{ .Env.VAR }}`
- Variables exported at the top of the justfile are already available to every recipe, so don't `export` them again inside recipes

**Conditional Rendering Rules:**

- For boolean flags (enabled/disabled features), use simple truthiness check: `{{- if .Env.VAR }}`
- The justfile should set the variable to "true" (or any non-empty value) to enable, or empty string to disable
- **DO NOT use**: `{{- if eq (.Env.VAR | default "false") "true" }}` - this is redundant
- **CORRECT**: `{{- if .Env.VAR }}` - simple and clean

**Example justfile pattern:**

```just
# At the top of justfile - define variables with defaults
export PROMETHEUS_NAMESPACE := env("PROMETHEUS_NAMESPACE", "monitoring")
export GRAFANA_HOST := env("GRAFANA_HOST", "")
export MONITORING_ENABLED := env("MONITORING_ENABLED", "")

# In recipes - use variables directly (already exported at top)
install:
    #!/bin/bash
    set -euo pipefail
    if gum confirm "Enable monitoring?"; then
        MONITORING_ENABLED="true"
    fi
    gomplate -f values.gomplate.yaml -o values.yaml
```

**Example gomplate template:**

```yaml
# values.gomplate.yaml
namespace: {{ .Env.PROMETHEUS_NAMESPACE }}
ingress:
  hosts:
    - {{ .Env.GRAFANA_HOST }}
{{- if eq .Env.MONITORING_ENABLED "true" }}
  monitoring:
    enabled: true
{{- end }}
```

### Prometheus ServiceMonitor Pattern

```just
export MONITORING_ENABLED := env("MONITORING_ENABLED", "")
export PROMETHEUS_NAMESPACE := env("PROMETHEUS_NAMESPACE", "monitoring")

install:
    if helm status kube-prometheus-stack -n ${PROMETHEUS_NAMESPACE} &>/dev/null; then
        if [ -z "${MONITORING_ENABLED}" ]; then
            if gum confirm "Enable Prometheus monitoring?"; then
                MONITORING_ENABLED="true"
            else
                MONITORING_ENABLED=""
            fi
        fi
    fi

    just utils::check-monitoring "${MONITORING_ENABLED}"
    # ... helm install

    if [ "${MONITORING_ENABLED}" = "true" ]; then
        kubectl label namespace ${NAMESPACE} buun.channel/enable-monitoring=true --overwrite
        gomplate -f servicemonitor.gomplate.yaml | kubectl apply -f -
    fi
```

ServiceMonitor template (`servicemonitor.gomplate.yaml`):

```yaml
{{- if eq .Env.MONITORING_ENABLED "true" }}
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-service
  namespace: {{ .Env.NAMESPACE }}
  labels:
    release: kube-prometheus-stack
spec:
  selector:
    matchLabels:
      app: my-service
  endpoints:
    - port: http
      path: /metrics
      interval: 30s
{{- end }}
```

**Requirements:** (1) Namespace label `buun.channel/enable-monitoring=true`, (2) ServiceMonitor label `release=kube-prometheus-stack`, (3) Deploy after helm install.

**MONITORING_ENABLED values:** Only `"true"` (enabled) or `""` (disabled). NEVER use `"false"` — templates that use the truthiness check `{{- if .Env.MONITORING_ENABLED }}` treat the non-empty string `"false"` as enabled. When a template needs a literal boolean, render it explicitly: `enabled: {{ if .Env.MONITORING_ENABLED }}true{{ else }}false{{ end }}`.

**Fail fast:** Any recipe that renders a ServiceMonitor MUST call `just utils::check-monitoring "${MONITORING_ENABLED}"` right after the prompt block and before creating any resources. It errors with an actionable message when `MONITORING_ENABLED=true` but kube-prometheus-stack (and thus the `monitoring.coreos.com/v1` CRDs) is not installed — otherwise `helm install` fails late with an opaque "no matches for kind ServiceMonitor" error after users/databases/OIDC clients have already been created.

### Authentication Flow

1. Keycloak provides OIDC identity for all services
2. Vault uses Keycloak for authentication via OIDC
3. Kubernetes API server validates tokens against Keycloak
4. All OIDC users automatically get cluster-admin role

### Environment Variables

The `.env.local` file (created by `just env::setup`) contains critical configuration:

- `LOCAL_K8S_HOST`: Internal SSH hostname
- `EXTERNAL_K8S_HOST`: External FQDN for k8s API
- `KEYCLOAK_HOST`: Keycloak FQDN
- `VAULT_HOST`: Vault FQDN
- `KEYCLOAK_REALM`: Realm name (default: buunstack)

### TypeScript Utilities

All scripts in `/keycloak/scripts/` follow this pattern:

- Use `@keycloak/keycloak-admin-client` for API operations
- Validate environment with `tiny-invariant`
- Load config from `.env.local` using `@dotenvx/dotenvx`
- Execute with `tsx` runtime

### Credential Storage Pattern

The credential storage approach depends on the type of secret and whether External Secrets Operator is available:

#### Secret Management Rules

1. **Environment File**: Do NOT write to `.env.local` directly for secrets. Use it only for configuration values.

2. **Two Types of Secrets**:

   **Application Secrets** (Metabase, Querybook, Superset, etc.):
   - When External Secrets Operator is available:
     - Store in Vault using `just vault::put`
     - Create ExternalSecret resources to sync from Vault to Kubernetes
     - Let External Secrets Operator create the actual Secret resources
   - When External Secrets Operator is NOT available:
     - Create Kubernetes Secrets directly
     - Do NOT store in Vault (even if Vault is available)

   ```bash
   if helm status external-secrets -n ${EXTERNAL_SECRETS_NAMESPACE} &>/dev/null; then
       # Store in Vault + create ExternalSecret
       just vault::put app/config key="${value}"
       gomplate -f app-external-secret.gomplate.yaml | kubectl apply -f -
   else
       # Create Kubernetes Secret directly (no Vault)
       kubectl create secret generic app-secret --from-literal=key="${value}"
   fi
   ```

   **Core/Admin Credentials** (PostgreSQL superuser, Keycloak admin, MinIO root, etc.):
   - When External Secrets Operator is available:
     - Store in Vault using `just vault::put` or `just vault::put-root`
     - Create ExternalSecret resources
   - When External Secrets Operator is NOT available:
     - Create Kubernetes Secrets directly
     - ALSO store in Vault if Vault is available (as backup)

   ```bash
   if helm status external-secrets -n ${EXTERNAL_SECRETS_NAMESPACE} &>/dev/null; then
       # Store in Vault + create ExternalSecret
       just vault::put-root postgres/admin username=postgres password="${password}"
       gomplate -f postgres-superuser-external-secret.gomplate.yaml | kubectl apply -f -
   else
       # Create Kubernetes Secret directly
       kubectl create secret generic postgres-cluster-superuser \
           --from-literal=username=postgres --from-literal=password="${password}"
       # ALSO store in Vault if available (backup for admin credentials)
       if helm status vault -n ${K8S_VAULT_NAMESPACE} &>/dev/null; then
           just vault::put-root postgres/admin username=postgres password="${password}"
       fi
   fi
   ```

3. **Helm Values Secret References**:
   - When Helm charts support referencing external Secrets (via `existingSecret`, `secretName`, etc.), use this pattern
   - Create the Secret using External Secrets (preferred) or directly as Kubernetes Secret
   - Reference the Secret in Helm values instead of embedding credentials

4. **Keycloak Client Configuration**:
   - Prefer creating Public clients (without client secret) when possible
   - Public clients are suitable for browser-based applications and native apps
   - Only use confidential clients (with secret) when required by the service

5. **Password Generation**:
   - Use `just utils::random-password` whenever possible to generate random passwords
   - Avoid using `openssl rand -base64 32` or other direct methods
   - This ensures consistent password generation across all modules

### Important Considerations

1. **Root Token**: Vault root token is required for initial setup.

2. **OIDC Configuration**: When creating services that need authentication:
   - Create Keycloak client with `just keycloak::create-client`
   - Configure service to use `https://${KEYCLOAK_HOST}/realms/${KEYCLOAK_REALM}`

3. **Cloudflare Tunnel**: Required hostnames must be configured with "no TLS verify" for self-signed certificates:
   - `ssh.domain` → SSH localhost:22
   - `vault.domain` → HTTPS localhost:443
   - `auth.domain` → HTTPS localhost:443
   - `k8s.domain` → HTTPS localhost:6443

4. **Helm Values**: All Helm charts use gomplate templates for dynamic configuration based on environment variables.

5. **Cleanup Operations**: Most modules provide cleanup recipes (e.g., `just keycloak::delete-user`) with confirmation prompts.

6. **Trino and Lakekeeper Integration**: When setting up Trino with Lakekeeper (Iceberg REST Catalog):
   - The Keycloak client MUST have service accounts enabled for OAuth2 client credentials flow
   - The `lakekeeper` client scope MUST be added to the Trino client
   - An audience mapper MUST be configured to set `aud: lakekeeper` in JWT tokens
   - Trino REQUIRES `fs.native-s3.enabled=true` to handle `s3://` URIs, regardless of vended credentials
   - When `vended-credentials-enabled=false`, static S3 credentials must be provided via environment variables
   - All these configurations are automatically applied by `just trino::install` when MinIO storage is enabled

## Testing and Validation

After setup, validate the stack:

```bash
# Test Kubernetes OIDC auth
kubectl --context <host>-oidc get nodes

# Test Vault OIDC auth
vault login -method=oidc
vault kv get secret/test

# Check service health
kubectl get pods -A
```

## Development Workflow

When adding new services:

1. Create module directory with justfile
2. Add gomplate templates for Helm values if needed
3. Store credentials in Vault using established patterns
4. Create Keycloak client if authentication required
5. Import module in main justfile

### Design Decisions

Record design decisions made during development in [docs/design-decisions.md](docs/design-decisions.md). Keep it minimal: leave out anything obvious, anything the code shows, and anything a code comment already explains.

### Helm Chart Installation Guidelines

1. **Helm Values Modification**:
   - Before changing values, read the chart's complete official values.yaml and the templates that consume the keys you touch: Helm usually ignores an unknown key without an error
   - Look for existing working examples in the official documentation
   - Change one setting at a time and test it before the next
   - When external database integration is needed, search for "external", "existing", "secret" patterns in values.yaml
   - Never assume configuration structure - always verify against official sources
   - If unsure about a configuration, ask the user to provide official documentation links

2. **Debugging Approach**:
   - When Helm deployments fail, check the generated Secret/ConfigMap contents first
   - Compare expected vs actual configuration values using kubectl describe/get
   - Check pod logs and environment variables to understand what the application is actually receiving
   - Test database connectivity separately before assuming chart configuration issues

3. **Resource Creation Consistency**:
   - When creating Secret/ExternalSecret/ConfigMap resources, follow patterns from existing modules
   - Maintain consistent naming conventions and label structures
   - Use the same YAML formatting and organization as other modules

4. **Core Component Protection**:
   - Keycloak, PostgreSQL, and Vault are core components
   - NEVER restart or reinstall these components without explicit user approval
   - These services are critical to the entire stack's operation

## Code Search

When searching TypeScript or Python code for structure (function definitions, call sites, imports), use the `ast-grep` skill. For justfiles, gomplate templates, and shell scripts, use plain text search: ast-grep has no grammar for just, and gomplate's `{{ }}` breaks YAML parsing.

## Code Style

- Indent lines with 4 spaces
- Do not use trailing whitespace
- It must pass the command: `just --fmt --check --unstable`
- Follow existing Justfile patterns
- Only write code comments when necessary, as the code should be self-explanatory (Avoid trivial comment for each code block)
- Write output messages and code comments in English

### Gitignored Files

Files ignored by `.gitignore` (e.g., `PLAN*.md` working notes) are local-only and do not exist for other users of the repository. Never reference them in anything that gets committed:

- Code comments, justfile recipes, templates, and scripts
- Documentation (`README.md`, `docs/`, module READMEs)
- Commit messages and pull request descriptions

If information from such a file is needed, write the relevant content directly into the committed file instead of linking or pointing to the ignored file.

### Markdown Style

When writing Markdown documentation:

1. **NEVER use ordered lists as section headers**:
   - Ordered lists indent content and are not suitable for headings
   - Use proper heading levels (####) instead of numbered lists for section titles

   ```markdown
   <!-- INCORRECT: Ordered list used as headers -->
   1. **Setup Instructions:**

   Details here...

   2. **Next Step:**

   More details...

   <!-- CORRECT: Use headings instead -->
   #### Setup Instructions

   Details here...

   #### Next Step

   More details...
   ```

2. **Always validate with markdownlint-cli2**:
   - Run from the project root directory to use `.markdownlint.yaml` config: `cd <top-dir> && markdownlint-cli2 <relative-path>`
   - Fix all linting errors to ensure consistent formatting
   - Pay attention to code block language specifications (MD040) and list formatting (MD029)

3. **Do not hard-wrap.** One paragraph, list item, or table row is one line, however long — never insert a newline mid-paragraph to hold some column width. `line-length` is disabled in `.markdownlint.yaml` for this reason; let the editor soft-wrap. Line breaks belong only where the document structure has one: between paragraphs, between list items, before and after a fenced block.

4. **Keep tables readable.** A table is for short cells in a few columns. When one would need too many columns, or cells that run to whole sentences, change the shape instead of squeezing it in: use a list when the rows are really items with a description, and split one table into several under their own headings when that makes it clearer.

5. **Revise the prose before finishing.** After writing or substantially editing a document, revise English prose with the `humanizer:humanizer` skill and Japanese prose with the `yomiyasu:yomiyasu` skill, then run markdownlint-cli2 on the result.

## Cartonaut

This project uses the Cartonaut plugin on top of Superpowers. Where a Cartonaut skill and a skill from another plugin disagree, follow Cartonaut; these project instructions take precedence over those skills.

Terms: Superpowers' "spec" or "design doc" is the PLAN (`PLAN.md`); its "plan" (written by writing-plans) is TASKS (`TASKS.md`).

The steps below are added to the Superpowers workflows in this project. They are required whenever those workflows run, whatever the size of the change:

- When this section is new, or a Cartonaut skill reports a missing prerequisite: invoke `cartonaut:setup`.
- `brainstorming`: right before writing the design doc, invoke `cartonaut:plan`. After the user approves the PLAN, do not invoke writing-plans in this session; tell the user how to start the execution session, and stop.
- `writing-plans`: save TASKS in the same directory as its PLAN, named after it: `PLAN.md` gives `TASKS.md`, and `PLAN-<topic>.md` gives `TASKS-<topic>.md`. Write the absolute path of the PLAN on its `**Spec:**` line.
- Executing a PLAN (the user asks you to execute `PLAN.md`, or to carry out its work) when no TASKS file matching that PLAN exists next to it: invoke `writing-plans` first to write TASKS, then execute TASKS with `subagent-driven-development` or `executing-plans`. Do not execute the PLAN directly.
- `subagent-driven-development` and `executing-plans`, after each task: when you append a task's completion to the ledger, invoke `cartonaut:design-decisions`.
- `subagent-driven-development` and `executing-plans`, when all tasks are complete (before the final whole-branch review, or before you report the work done when there is none): invoke `cartonaut:design-decisions`, then `cartonaut:spec`, then `cartonaut:review-guide`, then run the final review with `ce-code-review`, as a whole-branch review from the branch's merge base to HEAD. Each of these skills hands off to the next.
- `subagent-driven-development` and `executing-plans`, at finish (after the final review and its fixes, when there is a final review): invoke `cartonaut:design-decisions` once more, before you delete the plan's workspace. This call is unconditional: make it even when the final review produced no rulings or you think there is nothing to record, because the skill decides that, not you. Do not delete the workspace until it has run.

### Work Location for Feature Work

Each new feature is built in its own git worktree under `./worktrees/`, and a new Claude session started in that worktree carries out the work. This is the project's work-location rule for `cartonaut:plan`: the work location is a single repository (the worktree), and the PLAN location below overrides `.cartonaut/PLAN.md`.

- The brainstorming session runs in the main checkout at the repository root and stays there. When `cartonaut:plan` secures the work location, create the worktree with `git worktree add` from the repository root instead of invoking `using-git-worktrees`. Do not use `EnterWorktree` or any other native worktree tool, and do not move the current session into the worktree.
- Path and branch follow the existing worktrees: `git worktree add worktrees/feat/<topic> -b feat/<topic> main`, where `<topic>` is a short kebab-case name. If the worktree already exists for this work, reuse it.
- Prepare the worktree so recipes run there: symlink the main checkout's `.env.local` into it (`ln -s "$(pwd)/.env.local" worktrees/feat/<topic>/.env.local`, run from the repository root), then run `mise trust` inside the worktree.
- Save the PLAN at the worktree root: `worktrees/feat/<topic>/PLAN.md` (or `PLAN-<topic>.md` if `PLAN.md` already exists there). TASKS goes next to it, as the rules above say. Both are gitignored; never commit them.
- After the user approves the PLAN, give the command `cd worktrees/feat/<topic> && claude` and the sentence `Execute <absolute path to the PLAN>.`, then stop. The execution session works only inside that worktree.
- At finish, the execution session removes the worktree (`git worktree remove`) only after the final `cartonaut:design-decisions` call and after the user has chosen how to integrate the branch. The PLAN and TASKS are deleted with it.
