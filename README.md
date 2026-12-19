# 📦 Azure-Devops-Pipelines (Reusable Pipeline Templates)

This repository contains a collection of reusable **Azure Pipelines YAML templates** designed to standardize and simplify CI/CD workflows across multiple projects.

## 🧩 Index

- Templates:
  - [Common Usage](docs/templates/common-usage.md)
  - [ASP.NET Template](docs/templates/aspnet.md)
  - [Library Template](docs/templates/libnet.md)
- Features:
  - [Change Detection](docs/features/change-detection.md)
  - [Release Version](docs/features/release-version.md)
  - [Cancellation Audit](docs/features/cancellation-audit.md)
  - [ACA Deploy Job](docs/features/aca-deploy-job.md)
  - [Node Project Properties](docs/features/node-project-properties.md)
  - [Conditioned Job and Stage Wrappers](docs/features/conditioned-templates.md)
- Contributing:
  - [Script template conventions](docs/expression-and-syntax-guide/05-stage-job-task-conventions.md#3-orden-obligatorio-de-parametros)
- Releases:
  - [Patch Notes](docs/patchnotes.md)

## 🚀 How to Use

Reference this repository from the consumer pipeline:

```yaml
resources:
  repositories:
    - repository: hf-azure-pipelines-repo
      type: git
      name: https://github.com/hfrances/azure-devops-pipelines
      ref: refs/heads/master  # or a specific tag/branch

extends:
  template: standard/azure-pipelines-template-aspnet.yml@hf-azure-pipelines-repo
  parameters:
    param1: value1
    param2: value2
```

Canonical alias policy:
- Use `hf-azure-pipelines-repo` as the repository alias for this template repository.
- Do not use alternative aliases if you want nested template calls to resolve consistently.

For template behavior, branch rules, required variables, and optional files such as `<workingDirectory>/publish-extra-paths.conf` or `.azuredevops/publish-extra-paths.conf`, use the docs linked above.

## NuGet source resolution and authentication

[`resolve-and-authenticate-nuget-source-dotnet.yml`](scripts-templates/resolve-and-authenticate-nuget-source-dotnet.yml)
looks up `sourceName` in the package sources of `$(Solution.NugetConfig)`.
Pass `nugetConfigPath` when running outside solution discovery. Supply
`azureDevOpsServiceConnection` to authenticate the resolved Azure Artifacts
feed using workload identity federation. Invoke the template once per external
feed in each job that restores packages.

```yaml
- template: /scripts-templates/resolve-and-authenticate-nuget-source-dotnet.yml@azure-pipelines-repo-core
  parameters:
    sourceName: hmygroup
    azureDevOpsServiceConnection: sc-feed-hmygroup-wif
```

Omit the connection to resolve only. Each invocation updates
`$(ResolvedNuGetSourceUrl)` for subsequent steps in the job.

For isolated restores, run [`create-authenticated-nuget-config-dotnet.yml`](scripts-templates/create-authenticated-nuget-config-dotnet.yml)
after authentication with the same `nugetRestoreConnections` map. It exports
`$(AuthenticatedNuGetConfigPath)`. Delete the temporary file immediately
after use with an `always()` step. Agent restores need only authentication.

## .NET test helpers

The `scripts-templates/resolve-test-projects-dotnet.yml` helper discovers test
projects without requiring a .NET SDK, limits automatic discovery to the
configured solution, and exports `TestProjectsFound` and
`ResolvedTestProjects`. Discovery runs even when execution is disabled. Pass
`$(ResolvedTestProjects)` as `excludedProjects` to exclude these paths from release
versioning and inferred packing. Pass `testMode` to
`scripts-templates/test-dotnet-projects.yml` to control execution (`auto`, `warning`,
or `disabled`).

`calculate-target-frameworks-dotnet.yml` resolves one or more solution/project
patterns, supports `.sln`, `.slnx`, and `??proj` inputs, follows transitive
`ProjectReference` files, and processes the resulting graph once. It exports
separate framework variables for the complete graph, test projects, and the
optional publish project:

- `BuildParameters.TargetFramework_*`
- `BuildParameters.TargetFramework_Test_*`
- `BuildParameters.TargetFramework_Publish_*`

The helper only calculates variables. `UseDotNet` installs any pending SDKs;
restore, build, test, and publish remain responsibilities of the consuming
pipeline templates.

The `scripts-templates/get-project-properties-node.yml` helper reads a Node
`package.json`, validates its `Dockerfile`, logs the detected project
properties, and exports `MainProject.*` and `NodeProject.*` variables.

## 📖 Official Documentation

For more details on how to structure and use templates in Azure Pipelines, refer to the official Microsoft documentation:  
👉 [Azure Pipelines YAML schema - Extends](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/templates?view=azure-devops&pivots=templates-extends)

## © Copyright
Copyright (c) 2021-2026 Hector Frances

## 🤝 Contributing
Issues and pull requests are welcome! See the contribution guidelines (coming soon).

## 📜 License
This project is licensed under the terms of the [GNU General Public License v3.0](LICENSE).
