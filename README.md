# Azure DevOps — Multi-Stage CI/CD Pipeline

An Azure DevOps pipeline YAML that builds a .NET 8 Blazor Server app and deploys it to Azure using Bicep for infrastructure and `az webapp deploy` for the app itself.

## Pipeline Stages

| Stage | What it does |
|---|---|
| `Build` | `dotnet restore` → `dotnet build` → `dotnet publish` → publish artifact |
| `DeployInfra` | `az deployment sub create` with subscription-scoped Bicep; captures web app name and workspace ID as pipeline variables |
| `DeployApp` | `az webapp deploy` with the published zip artifact |
| `PostDeploy` | Uploads and publishes a PowerShell runbook to the Automation Account |

## What it shows
- Multi-stage pipeline with `dependsOn` and `condition` gates
- Passing outputs from an infrastructure stage (`az deployment ... --query properties.outputs`) as variables into downstream stages
- `deployment` job type with `environment` for approval gates
- Azure CLI task (`AzureCLI@2`) with inline scripts
- Variable groups for secrets — no hardcoded values anywhere

## Part of a larger solution
This pipeline is extracted from a full CI/CD setup that also includes a test stage with Playwright end-to-end tests against a staging deployment slot, slot-swap to production, and a separate runbook-only pipeline for hotfixes.

## Stack
`Azure DevOps Pipelines` · `Bicep` · `.NET 8` · `Azure CLI` · `Azure App Service` · `Azure Automation`
