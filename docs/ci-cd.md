# Continuous deployment with GitHub Actions

[Documentation](README.md) | [MOSAIC](../README.md)

[`deploy.yml`](../.github/workflows/deploy.yml) deploys new application images to two existing
azd environments, **dev** and **prod**. When [CI](../.github/workflows/ci.yml) passes on a push to
`main`, it builds and deploys that exact commit to dev. Then it waits for a reviewer to approve the
`prod` GitHub environment and deploys the same commit to prod. You can also run it by hand from
the Actions tab, for any commit or branch, to dev only or to dev then prod.

- [What the pipeline does and doesn't do](#what-the-pipeline-does-and-doesnt-do)
- [Prod in an App Service Environment](#prod-in-an-app-service-environment)
- [One-time setup](#one-time-setup)
- [Run and approve a deployment](#run-and-approve-a-deployment)
- [Troubleshooting](#troubleshooting)

## What the pipeline does and doesn't do

Each environment's job runs `azd deploy api`, `azd deploy web` and `azd deploy portal`. Each
service is built remotely in that environment's container registry (ACR Tasks), and azd then
points the App Service at the new image through Azure Resource Manager. Last, the job checks
`/readyz` on the API and `/healthz` on the console and portal.

The pipeline **never provisions**. It doesn't run `azd provision` or `azd up`, so it never applies
the Bicep templates and never runs the Entra bootstrap hooks. There are three reasons for this.

- The bootstrap hooks create and change Entra app registrations and consent. They need directory
  administrator rights that a deployment identity shouldn't hold.
- The Bicep templates describe the public reference deployment. Running them against prod, which
  sits in an App Service Environment, would try to move the apps back to a public plan and reopen
  public network access.
- [Upgrades](upgrades.md#choose-the-update-mechanism) keeps provisioning a reviewed operator step,
  separate from deploying code.

So when a change touches `infra/`, `azure.yaml`, app settings or identity, an operator still runs
`azd provision` for that environment, before or after the pipeline deploys the code, as
[Upgrades](upgrades.md#when-provisioning-is-required) describes. For prod, apply the equivalent
change to its App Service Environment configuration by hand instead.

Dev and prod each build their own images from the same commit. The API image's dependencies come
from the locked `uv.lock`, so the two builds match. The pipeline does not promote one image
between registries.

## Prod in an App Service Environment

A GitHub-hosted runner can usually deploy to an App Service Environment, internal (ILB) ones
included. azd changes the app's container image through Azure Resource Manager, which is public,
and doesn't need to reach the app's private Kudu (SCM) site. Two steps can still need a runner
inside the network:

| Step | Works from a hosted runner when | Otherwise |
| --- | --- | --- |
| Remote image build | Prod's registry accepts the source upload and runs ACR Tasks, meaning public network access is enabled or the task runs in an ACR agent pool | Use a self-hosted runner in a VNet that can reach the registry, and an ACR Premium agent pool inside that VNet |
| Health check | The apps' URLs are reachable from the internet (an external ASE) | Set `MOSAIC_SMOKE_TEST` to `false` on the `prod` environment, or use a self-hosted runner in the VNet |

The prod apps also have to be able to pull from prod's registry inside the ASE. That's already
true if prod is running images today.

To use a self-hosted runner for prod, [add the runner](https://docs.github.com/actions/hosting-your-own-runners/managing-self-hosted-runners/adding-self-hosted-runners)
with a label such as `mosaic-prod`, give it the Azure CLI, curl and Git, and set the
**repository** variable `MOSAIC_PROD_RUNS_ON` to `["self-hosted", "mosaic-prod"]`. It must be a
repository variable, not an environment variable, because GitHub picks the runner before it
loads the environment. `MOSAIC_DEV_RUNS_ON` works the same way for dev.

## One-time setup

You need Owner, or User Access Administrator plus Contributor, on each environment's resource
group, and the right to create an Entra app registration (or a user-assigned managed identity).

### 1. Create a deployment identity for each environment

Use a separate identity for dev and for prod, so that a dev credential can never change prod.
These commands use app registrations. A user-assigned managed identity works too, with
`az identity create` and `az identity federated-credential create`.

```bash
# Repeat with ENV=prod and prod's subscription and resource group.
ENV=dev
SUBSCRIPTION_ID=<subscription-id>
RESOURCE_GROUP=<resource-group>

APP_ID=$(az ad app create --display-name "mosaic-deploy-$ENV" --query appId -o tsv)
az ad sp create --id "$APP_ID"

az ad app federated-credential create --id "$APP_ID" --parameters "{
  \"name\": \"github-$ENV\",
  \"issuer\": \"https://token.actions.githubusercontent.com\",
  \"subject\": \"repo:<owner>/<repo>:environment:$ENV\",
  \"audiences\": [\"api://AzureADTokenExchange\"]
}"

az role assignment create --assignee "$APP_ID" --role Contributor \
  --scope "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/$RESOURCE_GROUP"
echo "AZURE_CLIENT_ID=$APP_ID"
```

The subject must name the GitHub environment (`environment:dev` or `environment:prod`) exactly,
with the repository's owner and name as GitHub shows them. Because each credential trusts only
its own environment, prod's identity can only be used by a job that passed prod's approval.

Contributor on the resource group covers what the pipeline does: it reads the apps and registry,
runs ACR builds and updates the apps' container settings. It grants no data access and no role
assignments. If prod's registry is in a different resource group, also grant
`Contributor` on that registry.

### 2. Create the GitHub environments

In the repository's **Settings > Environments**, create `dev` and `prod`. On `prod`:

- Under **Required reviewers**, add the people who approve production deployments.
- Under **Deployment branches and tags**, choose **Selected branches and tags** and add `main`.
  The pipeline deploys commits from `main`; a manual run of another branch then stops at prod.

### 3. Set each environment's variables

Set these as **environment variables** (not secrets; none of them is secret) on both `dev` and
`prod`. Read the azd values from the operator checkout that deployed that environment, for
example `azd env get-value AZURE_RESOURCE_GROUP -e <env-name>`.

| Variable | Value |
| --- | --- |
| `AZURE_CLIENT_ID` | The deployment identity's application (client) ID from step 1 |
| `AZURE_TENANT_ID` | The Entra tenant ID |
| `AZURE_SUBSCRIPTION_ID` | The environment's subscription |
| `AZURE_ENV_NAME` | The azd environment name, such as `mosaic-dev` |
| `AZURE_LOCATION` | The azd environment's region, such as `eastus2` |
| `AZURE_RESOURCE_GROUP` | The resource group that holds the three apps and the registry |
| `MOSAIC_PYTHON_INDEX_URL` | Optional. The Python package index for the API build; defaults to `https://pypi.org/simple`. Use the same value as the azd environment |
| `AZURE_CONTAINER_REGISTRY_ENDPOINT` | Optional. The registry's login server; by default the pipeline uses the only registry in the resource group |
| `MOSAIC_SMOKE_TEST` | Optional. `false` skips the health check, for apps the runner can't reach |

Two optional **repository** variables pick the runners: `MOSAIC_DEV_RUNS_ON` and
`MOSAIC_PROD_RUNS_ON`, each a JSON value for `runs-on`. Both default to `"ubuntu-latest"`.

### 4. Check the apps carry their azd tags

azd finds each app by its `azd-service-name` tag (`api`, `web` or `portal`) in the resource group.
Apps that azd provisioned already have it. If prod's apps were recreated in the ASE by other
means, add the tags:

```bash
az resource tag --is-incremental --tags azd-service-name=api \
  --ids "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Web/sites/<api-app-name>"
```

## Run and approve a deployment

After the setup, merging to `main` deploys to dev once CI passes. The run then waits at **Deploy
to prod**; an approver opens the run, chooses **Review deployments**, selects `prod` and approves.
If nobody approves within 30 days, GitHub cancels the prod job.

To deploy by hand, open **Actions > Deploy > Run workflow**, enter a commit SHA or branch, and
choose **dev-then-prod** or **dev-only**.

Deployments to one environment queue behind each other and are never cancelled part-way. As in
[Upgrades](upgrades.md#choose-the-update-mechanism), the three services update one after another,
with no slot swap and no zero-downtime guarantee.

To roll back, run the workflow by hand with the earlier commit's SHA, or deploy a retained image
with `azd deploy <service> --from-package <image-reference>` as Upgrades describes.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `AADSTS700213` or `No matching federated identity record found` | The federated credential's subject doesn't match `repo:<owner>/<repo>:environment:<env>` exactly |
| `AuthorizationFailed` on `Microsoft.ContainerRegistry/registries/scheduleRun` | The identity has no role on the registry, which may sit in another resource group |
| azd can't find the `api`, `web` or `portal` resource | An app lacks its `azd-service-name` tag, or `AZURE_RESOURCE_GROUP` is wrong |
| The remote build fails to upload or start | Prod's registry blocks public access; see [Prod in an App Service Environment](#prod-in-an-app-service-environment) |
| The health check times out but the apps work in a browser | The runner can't reach the apps' private addresses; set `MOSAIC_SMOKE_TEST` to `false` or use a VNet runner |
| The prod job waits forever | It is waiting for a required reviewer to approve |
