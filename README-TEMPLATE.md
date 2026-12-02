# Java Application Template

## Agent command policy

Use the Tronador CLI (`tronador-cli`, installed as `tronador`) directly for project
initialization, README generation, and version workflows. The root `Makefile` is
retained only for compatibility.

- Run `tronador readme build` to render README output. If committed target/dependency
  documentation also needs refresh, run `tronador docs targets` first.
- Use `tronador versions` for branch and version workflows. Before starting a
  feature, verify that the active GitVersion configuration declares the intended
  `# Agents: WayOfWork=...` policy; missing or contradictory metadata is a blocker.
  `tronador versions feature start "<slug>"` starts from `develop` for GitFlow and
  from the configured primary branch for GitHub Flow or trunk-based development.
  Use the matching `publish` and `finish` subcommands, and use
  `tronador versions tag --publish` when creating and publishing a version tag.
- For destructive cleanup after a verified merge, use
  `tronador versions feature purge ... --allow-network`,
  `tronador versions hotfix purge ... --allow-network`, or
  `tronador versions release purge ... --allow-network`. Fail closed if the
  WayOfWork policy, merge evidence, authentication, or remote state is missing or
  contradictory; do not fall back to Make. For a GitFlow release merged into
  `support/*`, the release must also be back-integrated into `develop` before purge;
  otherwise Tronador intentionally refuses deletion. CI jobs must install the CLI first with
  `uses: cloudopsworks/install-tronador-cli@v1`.
- Run `tronador project version --generate --yes` only after verified GitHub-template
  or source-owner policy explicitly makes `_VERSION` writable. When authorized, the
  command only writes the guarded file; review, stage, and commit it through the normal
  feature-branch and pull-request flow. In downstream implementations `_VERSION` remains
  a protected template marker; marker presence or inherited prose never grants authority.

This repository is the **CloudOps Works Java application template** for bootstrapping a new Java service or library with Maven, GitHub Actions, and CloudOps Works delivery wiring already in place.

Use this template when you want a repository that already includes:

- a Maven project skeleton
- CloudOps Works CI/CD configuration under `.cloudopsworks/`
- GitHub Actions workflows for PR validation, build, scan, release, and deploy
- deployment templates for Kubernetes, Lambda, Elastic Beanstalk, App Engine, Cloud Run, or library-only publishing

---

## What gets generated from this template

### Application scaffold
- `pom.xml` — base Maven definition with placeholder coordinates and a sample Spring Boot parent
- `src/main/java/.placeholder` — placeholder for application sources
- `src/test/.placeholder` — placeholder for tests
- `apifiles/` — API definition placeholders
- `Makefile` — deprecated compatibility wrappers for bootstrap and version operations

### Delivery scaffold
- `.cloudopsworks/cloudopsworks-ci.yaml` — repository governance and deployment routing
- `.cloudopsworks/vars/inputs-global.yaml` — global build/deploy defaults
- `.cloudopsworks/vars/inputs-*.yaml` — deployment-target templates
- `.cloudopsworks/vars/preview/` — preview-environment defaults when enabled
- `.cloudopsworks/vars/apigw/` — API Gateway templates when APIs are published
- `.cloudopsworks/gitversion.yaml` — compatibility/default GitFlow config for generated repositories
- `.cloudopsworks/gitversion_gitflow.yaml` — explicit GitFlow reference configuration
- `.cloudopsworks/gitversion_githubflow.yaml` — explicit GitHub Flow reference configuration
- `.github/workflows/` — reusable CI/CD orchestration

---

## Recommended bootstrap flow

### 1. Create a repository from this template
Create a new repository from `cloudopsworks/java-app-template`, then clone it locally.

### 2. Initialize the Maven metadata
From the root of the generated repository, run:

Install Tronador CLI v0.5.0 or newer and GitHub CLI, then authenticate `gh`
(`gh auth status` must succeed). Project initialization resolves the repository
owner through GitHub, so network access must be explicit:

```bash
tronador project init --allow-network
```

This command updates `pom.xml` to:
- set `artifactId` to the current directory name
- set the project version to `MajorMinorPatch-SNAPSHOT` derived from GitVersion

### 3. Replace the placeholder metadata in `pom.xml`
`tronador project init --allow-network` does not finish the Java project definition for you. Review and replace at least:

- `GROUP_ID`
- `ARTIFACT_ID`
- `VERSION`
- `NAME`
- `PACKAGE.MAIN.CLASS`
- `https://maven.pkg.github.com/ORG/REPO`

Also decide whether the sample Spring Boot parent and starter dependencies are appropriate for your project. The template intentionally keeps those as examples, not mandatory choices.

### 4. Create the real source layout
Replace the placeholder files with real code and tests:

- create your package structure under `src/main/java/`
- add tests under `src/test/java/`
- add or remove `apifiles/` depending on whether the service publishes API definitions

### 5. Verify the repository locally
```bash
mvn test
tronador project version
```

`tronador project version` writes a `VERSION` file and updates the Maven project version using GitVersion semantics.

---

## Template customization guide

### `pom.xml`
Review the generated Maven project before the first PR:

- choose the final `groupId`, `artifactId`, `name`, and `description`
- choose whether to keep Spring Boot as the parent
- set the correct Java version and main class
- keep or replace the example dependencies
- update `distributionManagement` if the package should publish somewhere other than GitHub Packages

### `README.md`
Replace the minimal template placeholder with repository-specific documentation:

- what the service or library does
- how to build and test it
- runtime or deployment assumptions
- required environment variables or credentials
- API or operational references

### `.cloudopsworks/cloudopsworks-ci.yaml`
This file controls repository governance and deployment routing.

Update these sections first:

#### `config`
- `branchProtection` — enable/disable branch protection automation
- `gitFlow.enabled` — keep `true` when using GitFlow branch conventions
- `gitFlow.supportBranches` — enable only if you maintain long-lived support branches
- `requiredReviewers`, `reviewers`, `owners`, `contributors` — repository governance

#### `cd.deployments`
This maps branch/tag flows to deployment environments.

Default mapping in this template:
- `develop` -> `dev`
- `release/**` -> `prod`
- internal `test` stage -> `uat`
- prerelease tags -> `demo`
- `hotfix` -> `hotfix`
- optional `support` mappings by version match

Adjust the environment names and routing rules to match your promotion model.

### `.cloudopsworks/vars/inputs-global.yaml`
This is the main global configuration file used by the workflows.

Set these values before the first pipeline run:
- `organization_name`
- `organization_unit`
- `environment_name`
- `repository_owner`
- `cloud`
- `cloud_type`

Common optional sections:
- `java` — JDK version, distribution, image variant
- `maven_options` — extra Maven flags
- `preview` — PR preview configuration
- `apis` — API Gateway deployment toggle
- `observability` — tracing/monitoring agent configuration
- `snyk`, `semgrep`, `trivy`, `sonarqube`, `dependencyTrack` — security and quality tooling
- `docker_inline`, `docker_args`, `custom_run_command`, `custom_usergroup` — container customization
- `is_library` — artifact-only mode
- `api_files_dir` — custom path for API definitions

**Artifact packaging:** `zipGlobs` (files to include) and `excludeGlobs` (files
to omit) have moved out of `.cloudopsworks/cloudopsworks-ci.yaml`. If your
project needs additional patterns, set either key as a top-level list in
`.cloudopsworks/vars/inputs-global.yaml`. Each list is merged with the
[blueprint defaults](https://github.com/cloudopsworks/blueprints/blob/v5.10/artifacts/config/java.yaml)
rather than replacing them. Omit both keys to use the defaults unchanged.

---

## Choose a deployment target

Each active environment should use exactly one matching deployment-target file under `.cloudopsworks/vars/`.

### Kubernetes / EKS / AKS / GKE
Use `inputs-KUBERNETES-ENV.yaml`.

Key fields:
- `container_registry`
- `cluster_name`
- `namespace`
- target-cloud credentials/settings
- optional Helm, secret, and external-secret overrides

### AWS Lambda
Use `inputs-LAMBDA-ENV.yaml`.

Key fields:
- `versions_bucket`
- `aws.region`
- Lambda runtime/handler settings
- IAM, VPC, trigger, and concurrency configuration

### AWS Elastic Beanstalk
Use `inputs-BEANSTALK-ENV.yaml`.

Key fields:
- `versions_bucket`
- `container_registry`
- `aws.region`
- Beanstalk platform, instance, networking, and port mappings

### Google App Engine
Use `inputs-APPENGINE.yaml`.

Key fields:
- `container_registry`
- `gcp.region`
- `gcp.project_id`
- `appengine.runtime`
- `appengine.type`
- `appengine.entrypoint_shell`

### Google Cloud Run
Use `inputs-CLOUDRUN.yaml`.

Key fields:
- `container_registry`
- `gcp.region`
- `gcp.project_id`
- `cloudrun.type`

### Library / no-deploy mode
Use `inputs-LIB-ENV.yaml` when the repository should publish artifacts but not deploy runtime infrastructure.

---

## Optional features

### Preview environments
Preview environments are configured from:
- `.cloudopsworks/vars/preview/inputs.yaml`
- `.cloudopsworks/vars/preview/values.yaml`

Enable them in `inputs-global.yaml`:

```yaml
preview:
  enabled: true
```

Use preview environments when pull requests from `feature/**` or `hotfix/**` should deploy isolated review environments.

### API Gateway publication
If the service publishes APIs, configure:
- `.cloudopsworks/vars/apigw/apis-global.yaml`
- `.cloudopsworks/vars/apigw/apis-dev.yaml`
- `.cloudopsworks/vars/apigw/apis-uat.yaml`
- `.cloudopsworks/vars/apigw/apis-prod.yaml`

Enable API deployment in `inputs-global.yaml`:

```yaml
apis:
  enabled: true
```

API definitions are read from `apifiles/` unless `api_files_dir` overrides the path.

### Helm values overrides
For Kubernetes targets, environment-specific Helm overrides live in:
- `.cloudopsworks/vars/helm/values-dev.yaml`
- `.cloudopsworks/vars/helm/values-uat.yaml`
- `.cloudopsworks/vars/helm/values-prod.yaml`

Use them to override ingress, probes, resources, autoscaling, environment variables, and other chart-level behavior without editing the blueprint chart.

---

## GitHub Actions workflow model

Important workflows in this template:

- `main-build.yml` — build, test, containerize, scan, and release/deploy on branch/tag events
- `pr-build.yml` — PR validation and optional preview deployment
- `deploy-container.yml` — push application container artifacts
- `deploy.yml` — standard deployment flow
- `deploy-blue-green.yml` — blue/green deployment flow
- `scan.yml` — SAST/SCA orchestration
- `environment-unlock.yml` / `environment-destroy.yml` — environment operations
- `automerge.yml`, `process-owners.yml`, Jira integration workflows, and slash-command workflows — repository automation
- `pr-close.yaml` — post-merge/tag cleanup actions

This template no longer includes `patch-management.yml`.

---

## Secrets and variables expected by workflows

The workflows expect GitHub repository or organization configuration for build, preview, and deploy credentials.

Typical examples:
- `BOT_TOKEN`
- `BUILD_AWS_ACCESS_KEY_ID` / `BUILD_AWS_SECRET_ACCESS_KEY`
- `DEPLOYMENT_AWS_ACCESS_KEY_ID` / `DEPLOYMENT_AWS_SECRET_ACCESS_KEY`
- `BUILD_GCP_CREDENTIALS` / `DEPLOYMENT_GCP_CREDENTIALS`
- `BUILD_AZURE_SERVICE_ID` / `BUILD_AZURE_SERVICE_SECRET`
- `DEPLOYMENT_AZURE_SERVICE_ID` / `DEPLOYMENT_AZURE_SERVICE_SECRET`
- runner, registry, region, and state configuration variables

Review the `with:` and `secrets:` blocks in the workflow files and align your repository settings before enabling deployments.

---

## Release and versioning expectations

This template repository follows semantic versioning.

- documentation/template-only fixes -> patch release
- backward-compatible template capability additions -> minor release
- breaking workflow or template contract changes -> major release

Version calculation is GitVersion-based, and release automation relies on commit and PR body annotations such as:
- `+semver: patch`
- `+semver: fix`
- `+semver: minor`
- `+semver: feature`
- `+semver: major`

This template ships three GitVersion-related files:
- `.cloudopsworks/gitversion.yaml` — compatibility/default GitFlow config for generated repositories
- `.cloudopsworks/gitversion_gitflow.yaml` — explicit GitFlow reference file
- `.cloudopsworks/gitversion_githubflow.yaml` — explicit GitHub Flow reference file

Use the explicit reference files when your generator or bootstrap logic wants to select a flow intentionally. Keep `gitversion.yaml` when you want the generated repository to retain the default GitFlow-compatible filename expected by older automation.

If you use the CloudOps Works release workflow, keep changes grouped by release intent so the generated version bump stays predictable.

---

## Recommended first-pass checklist for generated repositories

- [ ] Create the repo from this template
- [ ] Run `tronador project init --allow-network`
- [ ] Replace the `pom.xml` placeholders and choose the final parent/dependencies
- [ ] Replace `README.md` with project-specific documentation
- [ ] Add real application sources under `src/main/java`
- [ ] Add at least one test under `src/test/java`
- [ ] Update `.cloudopsworks/cloudopsworks-ci.yaml`
- [ ] Update `.cloudopsworks/vars/inputs-global.yaml`
- [ ] Configure exactly one deployment target file per active environment
- [ ] Configure preview settings if needed
- [ ] Configure API Gateway files if needed
- [ ] Add the required GitHub secrets and variables
- [ ] Run `mvn test`
- [ ] Run `tronador project version`
- [ ] Open a PR and verify `pr-build.yml`
- [ ] Merge and verify the first environment deployment or artifact publication

---

## Notes

- `.omx/`, `.omc/`, `.claude/`, `.opencode/`, and similar agent/tooling directories are intentionally ignored and are not part of the application template contract.
- The template is designed for CloudOps Works blueprint-backed automation; if you remove that integration, also prune the related workflows and `.cloudopsworks/` configuration.

---

### Native Azure and DigitalOcean deployments

Set one `cloud` and `cloud_type` in `.cloudopsworks/vars/inputs-global.yaml`, then copy the matching catalog from the [upgrade mapping below](#step-2--identify-the-deployment-type-for-each-environment-file)
to `.cloudopsworks/vars/inputs-<environment>.yaml` and replace its placeholders.
Only the Kubernetes deployment catalog is shared across clouds. The existing deployment and
preview jobs call the provider-specific Blueprint actions alongside AWS and GCP. Terragrunt
uses Terraform/OpenTofu to manage only application resources; provision
the selected target and its registry/state dependencies first.

- **Images:** AKS, DOKS, Azure Container Apps, Azure Web App in `image` mode, and
  DigitalOcean App Platform use the published image digest, never `latest`. DOKS needs
  DOCR image pull access in the target namespace (including ephemeral preview namespaces).
  App Platform uses the connected account's DOCR and runs a service or worker, not a Function.
- **ZIPs and static builds:** Set `azure.artifact_path` or
  `digitalocean.artifact_path` in the environment file to the checkout-relative prebuilt
  ZIP or static directory. Azure Web App selects `azure.webapp.artifact_mode: package`
  for a ready-to-run ZIP and an explicit Linux runtime; Functions ZIPs must include
  root-level `host.json`. Static builds need `index.html` and dedicated Storage/Spaces;
  DigitalOcean Spaces does not configure CDN, DNS, or routing.
- **Azure API Management:** Provision the APIM service separately with infrastructure
  IaC. To deploy APIs and policies alongside an Azure workload, set
  `apis.enabled: true` in `inputs-global.yaml` and copy
  `.cloudopsworks/vars/apigw/apis-AZURE-ENV.yaml` to
  `.cloudopsworks/vars/apigw/apis-<environment>.yaml`. Set
  `azure.apim.openapi_path` to a committed checkout-relative OpenAPI file.
  Policies here are API-scoped. The infrastructure project based on
  `terragrunt-project-template` owns the APIM service, global policies, shared
  products, and API-to-product associations. APIM is not an application
  deployment target.
- **Previews:** Set `preview.enabled: true` and `preview.kubernetes: true` and
  configure `preview/inputs.yaml` and `preview/values.yaml` for the existing AKS
  or DOKS cluster. Previews use a PR-specific namespace and state. Do not enable
  native blue/green on these targets.
- **Unsupported on DigitalOcean:** Functions, API Gateway policies (including
  `apis.enabled: true`), and device testing. Do not select these routes.

**Environment credentials and state:** Use the protected GitHub deployment environment,
not committed inputs. In Azure, configure OIDC federation with `AZURE_CLIENT_ID`,
`AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, optional `AZURE_RESOURCE_GROUP`, and
`AZURE_REGISTRY_CLIENT_ID` for image publication. In DigitalOcean, use scoped
`DIGITALOCEAN_TOKEN` and (for DOCR publishing) `DIGITALOCEAN_REGISTRY_TOKEN`.
Set separately scoped `DO_STATE_ACCESS_KEY_ID`/`DO_STATE_SECRET_ACCESS_KEY` and,
only for Spaces uploads, `SPACES_ACCESS_KEY_ID`/`SPACES_SECRET_ACCESS_KEY`.

Set `DEPLOYMENT_STATE_CONF` in the same environment, without secrets:

```json
{"type":"azurerm","resource_group_name":"state-rg","storage_account_name":"examplestate","container_name":"tfstate"}
```

Or for DigitalOcean:

```json
{"type":"spaces","region":"nyc3","bucket":"example-dedicated-state"}
```

## Upgrading from the Template

Repositories derived from this template stay in sync with upstream releases using the
`tronador repos` command set. An agent asked to "upgrade", "update from template",
"sync with template", "apply template changes", or "bump template version" should use
these commands — never fetch or apply template changes manually.

### Available upgrade commands

| Command | When to use |
|---|---|
| `tronador repos upgrade` | **Default — patch upgrade.** Pulls the latest patch within the **same minor version**. No breaking changes. Use for routine maintenance. |
| `tronador repos upgrade major` | Pulls the latest release within the **same major version**. May include workflow-level changes. |
| `tronador repos upgrade master` | Pulls from the template's `master` branch tip. Use only when explicitly asked to track the latest unreleased template state. |
| `tronador repos upgrade develop` | Pulls from the template's `develop` branch. Use only for pre-release or preview upgrades. |
| `tronador repos available` | Lists the latest available patch and major versions without modifying anything. Run this first to see what is available. |

### Upgrade workflow for agents

1. Run `tronador repos available` to see the current and latest available versions.
2. Choose the appropriate command (default: `tronador repos upgrade` for a routine patch upgrade).
3. Review the diff — the upgrade overwrites `.github/workflows/` and selected `.cloudopsworks/` metadata; application source files are never touched.
4. Commit the result with: `chore: upgrade from <template-name> <old-version> → <new-version> +semver: patch`
5. Use `/cw-release` to create and merge the hotfix PR (see [Release Workflow — use `cw-release`](#release-workflow--use-cw-release)).

> **Note:** `Makefile`, `.github/`, `.cloudopsworks/labeler.yml`,
> and `.cloudopsworks/LICENSE` are owned by the template and will be overwritten on every upgrade.
> Do not edit these files manually in derived repositories.

---

## AI-assisted upgrade of `.cloudopsworks/vars` configuration files

This section is a machine-readable protocol for AI agents performing a seamless, non-destructive upgrade of all configuration files under `.cloudopsworks/vars/` when a new template version is released. Follow the steps below in order.

### Upgrade overview

The template version locked into this repository is recorded in `.cloudopsworks/_VERSION`. The canonical upstream source is the GitHub repository `cloudopsworks/java-app-template`, pinned to the tag that matches the content of `_VERSION`.

An upgrade merges new keys, updated comments, and structural changes from the upstream template into local files **without overwriting values the operator has already set**.

---

### Step 1 — determine current and target versions

1. Read `.cloudopsworks/_VERSION` to get the **current locked version** (e.g., `v1.4.15`).
2. The **target version** is either supplied by the operator or is the latest release tag on `cloudopsworks/java-app-template`.
3. Fetch any upstream file from GitHub using the pattern:
   ```
   https://raw.githubusercontent.com/cloudopsworks/java-app-template/<version>/<path>
   ```
   Example:
   ```
   https://raw.githubusercontent.com/cloudopsworks/java-app-template/v1.4.15/.cloudopsworks/vars/inputs-global.yaml
   ```

---

### Step 2 — identify the deployment type for each environment file

Each `inputs-<name>.yaml` file under `.cloudopsworks/vars/` maps to a specific upstream template. Determine the type using the following priority order:

**Priority 1 — `Agents:` header comment**

If the file contains an `# Agents:` line in its header block, read `cloud` and `cloud_type` directly from it:

```yaml
# Agents: cloud=aws ; cloud_type=lambda
```

Multiple valid combinations may be listed separated by `|`:

```yaml
# Agents: cloud=aws|gcp|azure|digitalocean ; cloud_type=kubernetes
```

**Priority 2 — fallback to `inputs-global.yaml`**

If no `# Agents:` line is present, read the active `cloud` and `cloud_type` values from `.cloudopsworks/vars/inputs-global.yaml` and apply the mapping table below.

**`cloud` / `cloud_type` → upstream template file:**

| `cloud`                  | `cloud_type`                   | Upstream template file         |
|--------------------------|--------------------------------|--------------------------------|
| `aws`                    | `eks` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `azure`                  | `aks` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `gcp`                    | `gke` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `aws`                    | `lambda`                       | `inputs-LAMBDA-ENV.yaml`       |
| `aws`                    | `beanstalk`                    | `inputs-BEANSTALK-ENV.yaml`    |
| `gcp`                    | `appengine`                    | `inputs-APPENGINE.yaml`        |
| `gcp`                    | `cloudrun`                     | `inputs-CLOUDRUN.yaml`         |
| `aws` / `gcp` / `azure`  | `none` or library mode         | `inputs-LIB-ENV.yaml`          |
| `digitalocean` | `doks` or `kubernetes` | `inputs-KUBERNETES-ENV.yaml` |
| `azure` | `webapp` | `inputs-AZURE-WEBAPP-ENV.yaml` |
| `azure` | `function` | `inputs-AZURE-FUNCTION-ENV.yaml` |
| `azure` | `containerapp` | `inputs-AZURE-CONTAINERAPP-ENV.yaml` |
| `azure` | `static` | `inputs-AZURE-STATIC-ENV.yaml` |
| `digitalocean` | `appplatform` | `inputs-DIGITALOCEAN-APPPLATFORM-ENV.yaml` |
| `digitalocean` | `static` | `inputs-DIGITALOCEAN-STATIC-ENV.yaml` |

`inputs-global.yaml` always maps to the upstream `inputs-global.yaml` regardless of cloud type.

---

### Step 3 — upgrade deployment target files

The deployment target files identified by the Step 2 mapping table — such as `inputs-KUBERNETES-ENV.yaml`, `inputs-LAMBDA-ENV.yaml`, `inputs-BEANSTALK-ENV.yaml`, `inputs-APPENGINE.yaml`, `inputs-CLOUDRUN.yaml`, `inputs-LIB-ENV.yaml`, and mobile equivalents such as `inputs-ANDROID-ENV.yaml` and `inputs-XCODE-ENV.yaml` — are **scaffolding templates**. They provide placeholder structures and documented examples, not finalized operator configuration.

**Do not merge these files. Overwrite them.**

Upgrade procedure for each deployment target file:

1. **Before overwriting** — inspect the local file and record any operator-configured values (keys that have been uncommented and set to non-placeholder values).
2. **Replace the file** — overwrite the local file entirely with the upstream template version.
3. **Re-apply operator values** — after overwriting, set each previously recorded operator-configured value at its corresponding key in the new file.
4. **Copy in absent files** — if a deployment target file is present in the upstream template but absent locally, copy it in from the upstream template as a new file.

---

### Step 4 — merge `inputs-global.yaml`

`inputs-global.yaml` requires special handling because it contains mandatory operator identity fields alongside a large body of optional commented-out sections.

Merge procedure:

1. **Retain the four mandatory identity fields** verbatim at the top of the file:
   ```yaml
   organization_name: "..."
   organization_unit: "..."
   environment_name: "..."
   repository_owner: "..."
   ```
2. **Retain `cloud` and `cloud_type`** exactly as the operator set them.
3. **For every optional commented-out section** in the upstream template, check the local file:
   - If the operator **has uncommented and configured it** — keep the operator's values; update only surrounding comment text if it changed upstream.
   - If the section **is still fully commented out locally** — replace the entire commented block with the upstream version, capturing any new fields or updated documentation within it.
4. **Append new optional sections** that appear in the upstream template but are entirely absent locally, in fully commented-out form, preserving their upstream position and comments.

---

### Step 5 — upgrade subdirectory files

Apply the merge rules from Step 4 to every file in the following subdirectories, matching each local file to its corresponding upstream file at the same relative path:

- `.cloudopsworks/vars/preview/inputs.yaml`
- `.cloudopsworks/vars/preview/values.yaml`
- `.cloudopsworks/vars/apigw/apis-global.yaml`
- `.cloudopsworks/vars/apigw/apis-dev.yaml`
- `.cloudopsworks/vars/apigw/apis-uat.yaml`
- `.cloudopsworks/vars/apigw/apis-prod.yaml`
- `.cloudopsworks/vars/helm/values-dev.yaml`
- `.cloudopsworks/vars/helm/values-uat.yaml`
- `.cloudopsworks/vars/helm/values-prod.yaml`

---

### Step 6 — verify the protected `_VERSION` marker

Do not write `.cloudopsworks/_VERSION` during a manual downstream merge. It is a protected template-generation marker and may change only through the repository's verified, authorized template-upgrade owner (for example `tronador repos upgrade`). After all merges are verified, confirm the authorized upgrade recorded the expected template version; otherwise leave the marker unchanged and report the mismatch.

---

### Upgrade invariants

An agent performing this upgrade must **never**:

- Overwrite a field the operator has explicitly set to a non-placeholder value.
- Remove a commented-out operator value without first reporting it.
- Change the YAML structure of any active (uncommented) operator section.
- Alter a file's opening description comment (`# This file contains...`) unless the upstream version changed it.
- Modify `.cloudopsworks/cloudopsworks-ci.yaml`, `gitversion_*.yaml`, or any file under `.github/workflows/` as part of a vars upgrade — those follow their own upgrade path.
- Hand-edit or stage `_VERSION`; only the verified, authorized template-upgrade owner may change it after the file merges are complete.

---

### Conflict resolution

When a merge cannot be resolved automatically (for example, the upstream template restructured a section that the operator has customized):

1. Emit a diff showing both the upstream template block and the local operator block side by side.
2. Pause and present the conflict to the operator, asking which version to keep or whether a manual merge is needed.
3. Never silently choose one side.

---

## Release Workflow — use `cw-release`

All releases **must** be performed using the `cw-release` skill from the CloudOps Works skill set. Do **not** create release branches, hotfix branches, version tags, or release PRs manually — the skill owns the full GitFlow-aware release lifecycle for this repository.

### When to invoke `cw-release`

Use it whenever you are asked to:
- Release, ship, or publish a new version (patch, minor, or major)
- Create a hotfix or patch release
- Create a release branch or feature-merge PR
- Tag and publish a version

### How to run it

In Claude Code (CLI, IDE extension, or web):

```
/cw-release
```

### What the skill does

1. Detects the GitVersion flow in use (`gitversion_gitflow.yaml` or `gitversion_githubflow.yaml`).
2. Reads the repo-local release policy from `.cloudopsworks/cloudopsworks-ci.yaml`.
3. Drives the shared `tronador` CLI / `gh` release path end-to-end.
4. Creates the correct branch, PR, tag, and GitHub Release in the right sequence.

> **Do not** run `git tag`, `gh release create`, or the legacy Make release target directly. Always let `cw-release` orchestrate these steps to keep version history and CI consistent.
