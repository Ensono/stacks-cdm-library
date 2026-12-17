# Configuration-driven Maintenance Library (CDM Library)
The CDM Library acts a single centrally managed code repository which is integrated into the runtime code of the CDM Checks and Tasks framework via the pipeline. This enables the CDM framework to scale across multiple clients.

The CDM Library supports Pester variants enabling flexibility when invoking Pester tests. The CDM Library contains the follwing code:

- Checks:
    - Invoke-CDMCheck.ps1
    - Pester tests with Pester variants
- Integrations:
    - ADO
        - Invoke-ADOIntegration.ps1
        - CreateWorkItem.ps1
- PowerShell
    - Functions

## Local development with both repositories

For check development, clone this library and the
[CDM configuration repository](https://github.com/Ensono/stacks-configuration-driven-maintenance)
as sibling directories, then open their common parent folder as one VS Code
workspace:

```text
cdm-workspace/
├── stacks-cdm-library/
└── stacks-configuration-driven-maintenance/
```

Git and access to both repositories are needed to clone them. You can also open
this repository on its own; the configuration repository shows how checks are
configured and run in the pipeline.

The library contains the shared runner and Pester checks; the configuration
repository contains the client check configuration and pipeline wiring. Working
with both makes it easier to follow the flow end to end:

1. Decide whether the change belongs in the library, the configuration
   repository, or both, and inspect the closest existing check. For example,
   compare `checks/azure/azure_kubernetes_service/compliance/` here with
   `checks/azure/azure_kubernetes_service/` in the configuration repository.
2. Make the reusable check changes here and any client configuration or
   pipeline changes in the configuration repository. The pipeline uses a
   pinned library ref, so a client change that depends on a library change
   must use a ref containing that change.
3. Validate what is possible locally, then use the pipeline for integration
   validation. There is no repository-wide test command for this library.
   Running individual checks requires PowerShell, Pester and any
   check-specific modules, tools, credentials and target access. For example,
   executing the AKS check requires Azure credentials and cluster access; do
   not run it against live resources as a default validation step.

For configuration YAML, the other repository provides `taskctl lint`, which
requires taskctl and Docker. Its README describes the local helper and its
limitations. Keep credentials out of committed configuration, source files,
fixtures and logs.

## Orientation

- [Library runner and check flow](docs/runner-architecture.md)
- [Paired-repository architecture](https://github.com/Ensono/stacks-configuration-driven-maintenance/blob/main/docs/architecture.md)
- [Add a maintenance check](https://github.com/Ensono/stacks-configuration-driven-maintenance/blob/main/docs/add-maintenance-check.md)
- Agent skills: [create a library check](.github/skills/create-library-check/SKILL.md) and [review a library check](.github/skills/review-library-check/SKILL.md)

## Repository Structure
```
├───checks
│   ├───aws
│   │   ├───aws_elastic_kubernetes_service
│   │   │   └───compliance
│   │   ├───aws_kms_keystore_pem
│   │   │   └───compliance
│   │   └── aws_sm_cert
│   │       └── compliance
│   ├───azure
│   │   ├───azure_application_gateway
│   │   │   └───compliance
│   │   ├───azure_devops
│   │   │   └───compliance
│   │   └───azure_kubernetes_service
│   │       └───compliance
│   ├───digicert
│   │   └───compliance
│   ├── gcp
│   │   ├── bigquery_jobs
│   │   │   └── compliance
│   │   └── google_cloud_composer
│   │       └── compliance
│   ├───github
│   │   └───compliance
│   ├───ping
│   │   ├───ping_ds
│   │   │   └───compliance
│   └───terraform
│       └───compliance
├───integrations
│   └───ado
│       └───ensonodigitaluk
│           └───sre
└───powershell
    └───functions
```
