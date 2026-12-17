# Databricks Asset Bundles — End-to-End Azure Databricks CI/CD

![Azure Databricks](https://img.shields.io/badge/Azure-Databricks-0078D4)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF)
![YAML](https://img.shields.io/badge/Configuration-YAML-cb171e)
![PySpark](https://img.shields.io/badge/ETL-PySpark-orange)

## 1. Project overview

This repository demonstrates a code-driven CI/CD implementation for deploying Azure Databricks jobs and Lakeflow pipelines to development, test and production environments. It uses the healthcare claims Bronze–Silver–Gold pipeline as the example workload.

**Terminology:** Databricks Asset Bundles are now called **Declarative Automation Bundles**. The rename does not require changing the existing `databricks bundle` CLI commands or bundle YAML syntax.

## 2. What are Databricks Asset Bundles?

A bundle is a version-controlled definition of a Databricks project. It combines business code (notebooks, Python files and SQL) with declarative definitions of workspace resources (jobs, pipelines and other supported resources), plus configuration for deployment targets.

Instead of creating a job manually in three workspaces, define the job once in YAML, parameterize it and deploy the same reviewed source code to different environments.

## 3. End-to-end CI/CD architecture

![End-to-end Databricks Asset Bundles CI/CD architecture](assets/asset-bundles-cicd-architecture.png)

The developer works on a feature branch and can deploy to an isolated Dev environment. A pull request runs offline repository checks. After merge to main, GitHub Actions authenticates using workload identity federation, validates and deploys to Test, and runs the claims job. If Test succeeds, the production deployment job can proceed after the configured GitHub Environment approval.

**Important:** Configure production required reviewers before enabling the workflow. Merely naming a GitHub Environment `prod` does not establish an approval gate. The example deploys production resources but does not automatically execute a production data update.

## 4. Why use bundles?

| Traditional deployment | Bundle deployment |
| --- | --- |
| Manually create jobs and pipelines | Define resources in version-controlled YAML |
| Copy notebooks manually | Deploy reviewed project source |
| Hardcode workspace details | Externalize environmental values |
| Manual dependency configuration | Reference managed resource IDs using substitutions |
| Inconsistent setup across environments | Repeatable Dev/Test/Prod configuration |
| Difficult to review configuration changes | Pull requests and Git history |
| Manual release tracking | CI/CD jobs and deployment state |

Bundles automate supported Databricks resource deployment; they do not automatically migrate data, create an entire Azure landing zone, or replace all infrastructure provisioning tools.

## 5. Technology stack

| Component | Technology |
| --- | --- |
| Source control | GitHub |
| CI/CD | GitHub Actions |
| Deployment tool | Databricks CLI |
| Deployment definitions | YAML |
| Data engineering | Azure Databricks, PySpark, Lakeflow pipelines |
| Storage | ADLS Gen2 / Unity Catalog volumes |
| Data governance | Unity Catalog |
| Authentication | OAuth workload identity federation / OIDC |
| Monitoring | GitHub Actions logs, job runs and pipeline event log |
| Testing | Python unittest and a remote Test job execution |

## 6. Project structure

```text
asset-bundles/
├── databricks.yml
├── README.md
├── .gitignore
├── requirements-dev.txt
├── assets/
│   └── asset-bundles-cicd-architecture.png
├── resources/
│   ├── claims.pipeline.yml
│   └── claims.job.yml
├── src/
│   └── claims_pipeline.py
├── sample-data/
│   └── claims.csv
├── tests/
│   └── test_project.py
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## 7. Important bundle components

| Component | Purpose |
| --- | --- |
| `bundle.name` | Logical project name |
| `include` | Includes additional resource definition files |
| `resources` | Declares jobs, pipelines and other supported assets |
| `variables` | Deployment-time settings |
| `targets` | Specifies Dev, Test and Prod deployment configurations |
| `workspace` | Connection and deployment location settings |
| `mode` | Development or production deployment behavior |
| `run_as` | Identity that executes the deployed workflow |
| `permissions` | Resource access definitions when configured |
| `artifacts` | Build configuration for packaged code such as Python wheels |
| `sync` | Controls additional files included or excluded from deployment |

## 8. Main configuration: databricks.yml

The root [databricks.yml](databricks.yml) declares the project, loads resources, defines required variables and configures deployment targets:

```yaml
bundle:
  name: healthcare_claims_bundle

include:
  - resources/*.yml

variables:
  catalog:
    description: Existing Unity Catalog catalog for the target
  schema:
    description: Existing output schema for the target (unique per developer for dev)
  landing_path:
    description: Target-specific input path in an existing Unity Catalog volume
  run_principal:
    description: Application ID of the test or production service principal
    default: ""

targets:
  dev:
    default: true
    mode: development
  test:
    mode: production
    workspace:
      root_path: /Workspace/PlatformDeployments/.bundle/${bundle.name}/${bundle.target}
    run_as:
      service_principal_name: ${var.run_principal}
  prod:
    mode: production
    git:
      branch: main
    workspace:
      root_path: /Workspace/PlatformDeployments/.bundle/${bundle.name}/${bundle.target}
    run_as:
      service_principal_name: ${var.run_principal}
```

The workspace host is passed using `DATABRICKS_HOST` for each environment (rather than hardcoded in the YAML). For a larger organization, explicitly configured target workspace hosts can further prevent accidental cross-environment deployment.

The team-owned `/Workspace/PlatformDeployments` parent must be created with restricted ACLs by an administrator. Give the deployment service principal the necessary write access and execution identities the necessary read access; do not use a broadly writable Shared folder for production.

## 9. Pipeline resource definition

[resources/claims.pipeline.yml](resources/claims.pipeline.yml) describes the Lakeflow ETL pipeline:

```yaml
resources:
  pipelines:
    claims_pipeline:
      name: claims_pipeline
      catalog: ${var.catalog}
      schema: ${var.schema}
      serverless: true
      continuous: false
      development: false
      libraries:
        - file:
            path: ../src/claims_pipeline.py
      configuration:
        claims.landing_path: ${var.landing_path}
```

The code path points to the pipeline source. Catalog, schema and landing path are injected from bundle variables. This example assumes serverless Lakeflow pipelines are available; if not, configure supported classic pipeline compute and the edition required for expectations.

Dev mode supplies development behaviors through the bundle; Test and Prod use production mode for production-like execution.

## 10. Job resource definition

[resources/claims.job.yml](resources/claims.job.yml) creates a job that runs the pipeline:

```yaml
resources:
  jobs:
    claims_job:
      name: claims_job
      max_concurrent_runs: 1
      tasks:
        - task_key: refresh_claims
          pipeline_task:
            pipeline_id: ${resources.pipelines.claims_pipeline.id}
```

The substitution resolves the deployed pipeline ID in the selected environment. You do not need to manually copy different pipeline IDs for Dev, Test and Prod.

The example job is on demand. Add an approved schedule or upstream orchestration after validating production integration.

## 11. Dev, Test and Prod

| Configuration | Dev | Test | Prod |
| --- | --- | --- | --- |
| Target name | dev | test | prod |
| Bundle mode | development | production | production |
| Workspace | Development | Test | Production |
| Catalog example | healthcare_dev | healthcare_test | healthcare_prod |
| Schema example | claims_vamsi | claims | claims |
| Deployment identity | Developer | Test service principal | Prod service principal |
| Run identity | Developer by default | Test service principal | Prod service principal |
| Execution | Manual | Automated smoke run | Separately scheduled or triggered |
| Release control | Feature branch | Main branch CI | Main + configured approval |

Production mode is not synonymous with a production workspace. This template intentionally uses production mode in Test to simulate production behavior. Separate workspace hosts and catalogs are configured externally; separate schemas can also support smaller deployments.

## 12. Prerequisites

- Azure Databricks workspace(s) with Unity Catalog and appropriate Lakeflow compute.
- A current Databricks CLI that supports bundles (not the legacy CLI).
- Git, Python 3.12 for the example tests, and a GitHub repository.
- Existing target catalogs, schemas and landing volumes.
- User permissions for Dev and dedicated service principals for Test and Prod.
- GitHub Actions and properly configured deployment environments.
- The required team-owned deployment folder and workspace ACLs.

Example SQL for Dev, assuming an existing catalog and appropriate privileges:

```sql
CREATE SCHEMA IF NOT EXISTS healthcare_dev.claims_vamsi;
CREATE VOLUME IF NOT EXISTS healthcare_dev.claims_vamsi.landing;
```

Upload the included synthetic CSV to a `claims` subfolder of that volume. Repeat with the isolated Test catalog/schema. Do not put synthetic input in a real production landing area. Bundle file synchronization is not a substitute for provisioning an ADLS landing path or importing data into a volume.

## 13. Local development — Windows PowerShell

### Step 1: Check and initialize the tools

```powershell
databricks --version
git --version
python --version
```

For a new blank project, `databricks bundle init` can create a starter bundle. This repository already contains a bundle, so initialization is **not** required.

### Step 2: Authenticate interactively for Dev

```powershell
databricks auth login --host https://<your-dev-workspace> --profile DEV
$env:DATABRICKS_HOST = "https://<your-dev-workspace>"
$env:DATABRICKS_CONFIG_PROFILE = "DEV"
```

Run from the directory containing databricks.yml. Remove unrelated authentication environment variables from your shell if they conflict with your Dev profile.

### Step 3: Provide environment-specific bundle variables

```powershell
$env:BUNDLE_VAR_catalog = "healthcare_dev"
$env:BUNDLE_VAR_schema = "claims_vamsi"
$env:BUNDLE_VAR_landing_path = "/Volumes/healthcare_dev/claims_vamsi/landing/claims/"
```

### Step 4: Run local tests

```powershell
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests -v
```

### Step 5: Validate and deploy the bundle

```powershell
databricks bundle validate -t dev
databricks bundle deploy -t dev
databricks bundle summary -t dev
```

Validate resolves configuration and references and can connect to the workspace. Deploy uploads files and creates or updates declared resources. Summary displays the deployed resource information.

### Step 6: Execute and monitor the job

```powershell
databricks bundle run -t dev claims_job
```

In the target workspace, go to Jobs & Pipelines, locate the deployed resources, and inspect their run history and pipeline DAG.

## 14. GitHub Actions CI/CD setup

### Step 1: Create deployment environments

In GitHub repository settings, create environments named exactly `test` and `prod`. Restrict deployment branches appropriately, and configure required production reviewers (and prevent self-review where supported by your GitHub plan).

### Step 2: Configure authentication

Create or obtain a Databricks service principal for each environment. Assign each principal to only its authorized workspace. Have an account administrator create a Databricks workload identity federation policy for the repository and corresponding GitHub Environment.

The OIDC token issuer is GitHub Actions; the token audience and subject must match the policy. The exact subject format depends on repository creation/rename/transfer history and GitHub OIDC configuration, so follow the linked official GitHub federation guide rather than copying a guessed subject.

No permanent PAT or client secret is required by this OIDC example. Grant only the privileges required for the deployment folder, jobs/pipelines, catalog/schema and data access. This starter uses the same service principal for deployment and execution within each environment; larger teams may intentionally separate these identities.

### Step 3: Add environment-scoped GitHub Actions variables

Set the following in each environment's configuration:

| GitHub variable | Test example | Prod example |
| --- | --- | --- |
| DATABRICKS_HOST | https://test-workspace-url | https://prod-workspace-url |
| DATABRICKS_CLIENT_ID | Test SP application ID | Prod SP application ID |
| CATALOG | healthcare_test | healthcare_prod |
| SCHEMA | claims | claims |
| LANDING_PATH | /Volumes/healthcare_test/claims/landing/claims/ | /Volumes/healthcare_prod/claims/landing/claims/ |

These identifiers are configuration values, not credentials. Protect environment configuration access and never commit actual tokens, client secrets or healthcare data.

### Step 4: Enable the workflow

The complete workflow is [.github/workflows/ci-cd.yml](.github/workflows/ci-cd.yml).

It implements:

1. Pull requests to main: Python source/config/sample-data checks only; no workspace authentication.
2. Pushes to main: run the same checks, authenticate to Test, validate and deploy the Test bundle.
3. Execute the deployed Test claims job; the CLI waits for the run to finish.
4. Proceed only after Test succeeds and the GitHub production environment's configured protection rules permit the job.
5. Authenticate to Prod, validate/deploy the same commit using Prod variables and show the deployment summary.
6. Do not automatically run production data processing in this starter.

The key Test deployment steps are:

```yaml
- uses: actions/checkout@v4
- uses: databricks/setup-cli@main
- name: Validate test bundle
  run: databricks bundle validate -t test
- name: Deploy test resources
  run: databricks bundle deploy -t test
- name: Execute test pipeline job
  run: databricks bundle run -t test claims_job
```

The workflow sets `DATABRICKS_AUTH_TYPE=github-oidc`, passes host and client ID, and grants `id-token: write` to deployment jobs only.

For organizational production use, pin third-party actions to approved immutable commit SHAs and pin/test the CLI version. The starter uses recognizable action refs from public examples for readability.

## 15. What happens during deployment?

1. The CLI loads databricks.yml and included resources.
2. It applies the selected target, variables, mode and identity settings.
3. It validates configuration and builds any configured artifacts.
4. Project files are synchronized to the target deployment location.
5. Databricks resources are created or updated based on configuration and tracked deployment state.
6. Resource-reference substitutions link the job to the pipeline.
7. A subsequent bundle run triggers the already deployed resource.

The bundle's identity depends on its workspace deployment path, bundle name and target. Use stable paths and stable resource keys so deployments update the intended resources. An accidental change of deployment identity can create duplicate resources or interfere with another deployment.

## 16. CLI cheat sheet

| Command | Purpose |
| --- | --- |
| `databricks bundle init` | Initialize a project from a template |
| `databricks bundle validate -t dev` | Validate resolved bundle configuration |
| `databricks bundle deploy -t dev` | Create or update resources |
| `databricks bundle run -t dev claims_job` | Execute deployed job |
| `databricks bundle summary -t dev` | Show deployment and resources |
| `databricks bundle generate` | Generate supported resource definitions from existing assets |
| `databricks bundle deployment bind` | Associate a bundle resource with an existing workspace resource |
| `databricks bundle destroy -t dev` | Remove resources managed by the selected deployment |

Inspect each command's CLI help. Destroy is a destructive action; review the exact target and affected resources before using it. Do not use it as a production rollback strategy.

## 17. Deployment vs. execution

| Deployment | Execution |
| --- | --- |
| Uploads source files | Reads input data |
| Creates/updates job and pipeline definitions | Starts computation |
| Uses deployment identity | Uses configured run identity |
| `bundle deploy` | `bundle run` |
| Releases code and configuration | Processes records and changes data |

Deployment does not itself mean the pipeline ran successfully or that data was migrated. The Test workflow expressly runs the deployed job after deployment.

## 18. Monitoring and testing

Offline tests check Python syntax, target declarations, resource references, and the synthetic sample fixture. They do not execute PySpark or validate actual Databricks permissions and resource schemas.

The Test job execution is a remote smoke test, not full end-to-end business reconciliation. For the first update using only the sample file, expected outputs are:

| Dataset | Expected records |
| --- | ---: |
| bronze_claims | 5 |
| silver_claims | 3 |
| claims_quarantine | 2 |
| gold_daily_claims | 3 |

Valid claim amounts total 2250.00. Query the Test output after the run and verify expectations and counts. Add automated workspace-level integration assertions for production release gating; the supplied workflow does not enforce these exact output counts remotely.

Monitor GitHub Actions step logs, Databricks job runs, pipeline event logs, quality metrics, and downstream reports.

## 19. Rollback and troubleshooting

| Situation | Recommended action |
| --- | --- |
| Invalid YAML or unresolved variables | Inspect validation output; correct mapping or environment values |
| Authentication failure | Check host, principal, federation subject/audience, and environment permissions |
| Cannot create workspace files | Confirm ACLs on the controlled deployment folder |
| Run-as permission denied | Confirm identity assignment and appropriate permissions on the principal |
| Pipeline compute fails | Check serverless availability and workspace compute settings |
| Table access denied | Verify Unity Catalog and volume privileges |
| Duplicate deployments | Verify workspace, root path, bundle target and stable resource keys |
| Failed Test job | Review flow logs; fix source and submit a new PR |
| Bad production release | Redeploy last approved compatible code using the same target and bundle identity, after impact analysis |

Reverting code is not equivalent to restoring data or streaming checkpoints. Coordinate Delta restore/reprocessing, schema compatibility and downstream reconciliation separately. Avoid force deployment, forced locks or full refreshes without understanding the impact.

## 20. Bundles vs. Terraform vs. declarative pipelines

| Tool | Primary responsibility |
| --- | --- |
| Terraform / Bicep | Provision Azure and Databricks platform infrastructure (depending on provider/resources) |
| Databricks Asset Bundles | Package and deploy application code and supported Databricks workflow resources |
| Lakeflow Spark Declarative Pipelines | Perform ETL, streaming transformations, quality checks and dataset refreshes |
| GitHub Actions | Orchestrate source-control release checks and deployment commands |

Example: Bicep or Terraform provisions the Azure platform. A bundle deploys the ETL definitions, while Lakeflow processes the healthcare claims records.

## 21. Security and best practices

- Use workload identity federation rather than long-lived personal access tokens when it is available.
- Separate Dev/Test/Prod variables, identities, data locations and privileges.
- Restrict production deployment folder write permissions.
- Protect the main branch with reviews and required CI checks.
- Configure GitHub Environment deployment protections and verify approval behavior.
- Maintain stable target paths and resource keys.
- Keep business logic in source files, deployment configuration in YAML, and secrets out of Git.
- Test the same reviewed commit in Test before release to Prod.
- Monitor job and pipeline runs; implement alerts and runbooks.
- Use approved immutable action refs and CLI versions for production.
- Do not publish real patient or veteran records to GitHub; the included data is synthetic.

## 22. Important interview questions

**What is a Databricks Asset Bundle?** A version-controlled deployment unit containing source code, resource definitions and environment-specific configuration.

**Why use bundles?** To automate consistent deployments, reduce manual setup, support code review, and integrate testing and controlled releases into CI/CD.

**How do you deploy the same code to different environments?** Define targets and supply target-specific workspace, catalog, schema and other deployment variables.

**What is the difference between validate, deploy and run?** Validate checks the configuration, deploy creates or updates remote resources, and run executes an already deployed resource.

**How do you connect a job to a pipeline without hardcoding resource IDs?** Use a bundle substitution such as `${resources.pipelines.claims_pipeline.id}`.

**How do you authenticate through GitHub?** Configure a Databricks service principal and a GitHub workload identity federation policy; use short-lived OIDC credentials in the CI deployment jobs.

**How do you handle deployment failure?** Stop promotion, inspect validation or API errors, fix the configuration and rerun the release. Use stable deployment paths and assess data impact before rollback.

**Are Asset Bundles the same as declarative pipelines?** No. Bundles deploy the pipeline definition; the pipeline engine executes data transformations.

## 23. Interview-ready answer

In an Azure Databricks data engineering project, I would use Databricks Asset Bundles to implement CI/CD across Dev, Test and Prod. I would maintain pipeline code and resource definitions in GitHub and use databricks.yml to define targets and environment-specific variables. Developers would work in feature branches and create pull requests for review and automated checks. Once changes are merged into main, GitHub Actions would authenticate with a Databricks service principal using workload identity federation, validate and deploy the bundle to Test, and execute the job to verify the deployment. After testing and production approval, the same commit would be deployed to Prod using its separate workspace, catalog, schema and run identity. This removes manual job configuration and makes the release process repeatable, traceable and easier to maintain.

## 24. Official references

- [What are Declarative Automation Bundles?](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/)
- [Configuration reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference)
- [Bundle resource examples](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resource-examples)
- [Bundle resource reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources)
- [Variables and substitutions](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/variables)
- [Deployment modes](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/deployment-modes)
- [Run identity](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/run-as)
- [GitHub Actions workload identity federation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-github)
- [CLI bundle commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands)
- [Deploy pipelines with bundles](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial)

**Validation status:** This starter has passed offline Python, YAML/reference and sample-data checks. The Databricks CLI is not installed in the authoring environment, and no live Databricks workspace or GitHub deployment was accessed. Replace the illustrative environment values, configure permissions and review the production gate before executing it.
