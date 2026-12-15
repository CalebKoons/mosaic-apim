# Continuous deployment with Azure Pipelines

[Documentation](README.md) | [MOSAIC](../README.md)

[`.azdo/pipelines/deploy.yml`](../.azdo/pipelines/deploy.yml) is an Azure DevOps pipeline that
deploys new application images to two existing azd environments, **dev** and **prod**. Each push
to `main` builds and deploys that commit to dev. The prod stage then waits for an approver on the
`mosaic-prod` Azure DevOps environment and deploys the same commit to prod. You can also run it by
hand for any commit, with or without the prod stage.

The repository's [CI](../.github/workflows/ci.yml) stays in GitHub Actions. The pipeline deploys
what reaches `main`, so keep `main` protected so that a pull request can merge only after CI passes.

- [What the pipeline does and doesn't do](#what-the-pipeline-does-and-doesnt-do)
- [Prod in an App Service Environment](#prod-in-an-app-service-environment)
- [One-time setup](#one-time-setup)
- [Run and approve a deployment](#run-and-approve-a-deployment)
- [Troubleshooting](#troubleshooting)

## What the pipeline does and doesn't do

Each stage runs `azd deploy api`, `azd deploy web` and `azd deploy portal`, each in its own
`AzureCLI@2` step that signs in with the stage's service connection. Each service is built
remotely in that environment's container registry (ACR Tasks), and azd then points the App
Service at the new image through Azure Resource Manager. Last, the stage checks `/readyz` on the
API and `/healthz` on the console and portal.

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
`azd provision` for dev, before or after the pipeline deploys the code, as
[Upgrades](upgrades.md#when-provisioning-is-required) describes. For prod, apply the equivalent
change to its App Service Environment configuration by hand instead.

Dev and prod each build their own images from the same commit. The API image's dependencies come
from the locked `uv.lock`, so the two builds match. The pipeline does not promote one image
between registries.

## Prod in an App Service Environment

A Microsoft-hosted agent can usually deploy to an App Service Environment, internal (ILB) ones
included. azd changes the app's container image through Azure Resource Manager, which is public,
and doesn't need to reach the app's private Kudu (SCM) site. Two steps can still need an agent
inside the network:

| Step | Works from a Microsoft-hosted agent when | Otherwise |
| --- | --- | --- |
| Remote image build | Prod's registry accepts the source upload and runs ACR Tasks, meaning public network access is enabled or the task runs in an ACR agent pool | Use a VNet-connected agent that can reach the registry, and an ACR Premium agent pool inside that VNet |
| Health check | The apps' URLs are reachable from the internet (an external ASE) | Set `MOSAIC_SMOKE_TEST` to `false` in `mosaic-prod`, or use a VNet-connected agent |

The prod apps also have to be able to pull from prod's registry inside the ASE. That's already
true if prod is running images today.

For a VNet-connected agent, create a
[Managed DevOps Pool](https://learn.microsoft.com/azure/devops/managed-devops-pools/overview) with
VNet injection into a subnet that can reach the ASE and registry, or register self-hosted agents
in a pool. The agent needs bash, curl, Git and the Azure CLI. Then change the `prodPool`
parameter's default in `deploy.yml` to the pool, for example `name: mosaic-prod-vnet` in place
of `vmImage: ubuntu-latest`, and allow the pipeline to use that pool.

## One-time setup

You need Project Administrator (or Endpoint Creator plus pipeline and environment admin rights)
in the Azure DevOps project, Owner or User Access Administrator on each environment's resource
group, and the right to create an Entra app registration.

### 1. Create the service connections

In **Project settings > Service connections**, create two **Azure Resource Manager** connections
with **Workload identity federation (automatic)**:

| Name | Scope |
| --- | --- |
| `mosaic-dev-azure` | Dev's subscription, resource group = dev's resource group |
| `mosaic-prod-azure` | Prod's subscription, resource group = prod's resource group |

The names must match, because the pipeline refers to them. Automatic creation makes an app
registration with a federated credential for each connection and gives it Contributor on the
resource group. Leave **Grant access permission to all pipelines** off; you'll authorize the
pipeline on first run.

Contributor on the resource group covers what the pipeline does: it reads the apps and registry,
runs ACR builds and updates the apps' container settings. It grants no data access and no role
assignments. If prod's registry is in a different resource group, also grant the connection's
identity `Contributor` on that registry.

If your account can't create app registrations, ask an Entra administrator for one per
environment and use **Workload identity federation (manual)**. Azure DevOps then shows the
issuer and subject to add as the app's federated credential.

### 2. Create the environments and approvals

In **Pipelines > Environments**, create `mosaic-dev` and `mosaic-prod` with no resources. On
both, open **Approvals and checks** and add **Exclusive lock**, so that two runs never deploy to
the same environment at once. On `mosaic-prod`, also add:

- **Approvals**, naming the people who approve production deployments.
- **Branch control**, allowing only `refs/heads/main`.

Add the same branch control to the `mosaic-prod-azure` service connection's **Approvals and
checks**, so that no other pipeline or branch can use prod's credential.

### 3. Create the variable groups

In **Pipelines > Library**, create variable groups `mosaic-dev` and `mosaic-prod`. None of these
values is secret. Read the azd values from the operator checkout that deployed that environment,
for example `azd env get-value AZURE_RESOURCE_GROUP -e <env-name>`.

| Variable | Value |
| --- | --- |
| `AZURE_ENV_NAME` | The azd environment name, such as `mosaic-dev` |
| `AZURE_LOCATION` | The azd environment's region, such as `eastus2` |
| `AZURE_SUBSCRIPTION_ID` | The environment's subscription |
| `AZURE_RESOURCE_GROUP` | The resource group that holds the three apps and the registry |
| `MOSAIC_PYTHON_INDEX_URL` | Optional. The Python package index for the API build; defaults to `https://pypi.org/simple`. Use the same value as the azd environment |
| `AZURE_CONTAINER_REGISTRY_ENDPOINT` | Optional. The registry's login server; by default the pipeline uses the only registry in the resource group |
| `MOSAIC_SMOKE_TEST` | Optional. `false` skips the health check, for apps the agent can't reach |

### 4. Create the pipeline

In **Pipelines > New pipeline**, choose **GitHub (YAML)**, pick this repository (install the Azure
Pipelines GitHub app if asked), choose **Existing Azure Pipelines YAML file** and select
`/.azdo/pipelines/deploy.yml`. Save it without running, then rename it, for example to
`mosaic-deploy`.

On the first run, Azure DevOps asks you to permit the pipeline to use the two service
connections, the two variable groups and the two environments. Approve each once.

### 5. Check the apps carry their azd tags

azd finds each app by its `azd-service-name` tag (`api`, `web` or `portal`) in the resource group.
Apps that azd provisioned already have it. If prod's apps were recreated in the ASE by other
means, add the tags:

```bash
az resource tag --is-incremental --tags azd-service-name=api \
  --ids "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Web/sites/<api-app-name>"
```

## Run and approve a deployment

After the setup, each push to `main` deploys to dev. Pushes that arrive during a run are batched
into the next one. The run then waits at **Deploy to prod**; an approver opens the run and
chooses **Review > Approve**. An approval that nobody gives within the check's timeout (30 days
by default) fails the stage.

To deploy by hand, choose **Run pipeline**, pick a branch or enter a commit, and clear **Continue
to prod after dev** for a dev-only run. Prod accepts only commits from `main`.

With the exclusive lock, runs deploy to an environment one at a time. As in
[Upgrades](upgrades.md#choose-the-update-mechanism), the three services update one after another,
with no slot swap and no zero-downtime guarantee.

To roll back, run the pipeline by hand for the earlier commit, or deploy a retained image with
`azd deploy <service> --from-package <image-reference>` as Upgrades describes.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `AADSTS700213` or `No matching federated identity record found` | The service connection's federated credential doesn't match; re-verify the connection, or fix the subject on a manual connection |
| The run waits with "needs permission to access a resource" | Permit the pipeline to use the service connection, variable group or environment |
| `AuthorizationFailed` on `Microsoft.ContainerRegistry/registries/scheduleRun` | The connection's identity has no role on the registry, which may sit in another resource group |
| azd can't find the `api`, `web` or `portal` resource | An app lacks its `azd-service-name` tag, or `AZURE_RESOURCE_GROUP` is wrong |
| The remote build fails to upload or start | Prod's registry blocks public access; see [Prod in an App Service Environment](#prod-in-an-app-service-environment) |
| The health check times out but the apps work in a browser | The agent can't reach the apps' private addresses; set `MOSAIC_SMOKE_TEST` to `false` or use a VNet-connected agent |
| The prod stage is skipped | The run wasn't for `main`, or **Continue to prod after dev** was cleared |
