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
this repository on its own. The paired workspace makes it easier to follow
shared check implementation alongside client configuration and pipeline wiring.

Choose the appropriate repository, inspect a similar check, make the required
changes and validate locally before relying on the pipeline. See the
[runner guide](docs/runner-architecture.md) for execution and validation
details and the check quickstart below for the end-to-end workflow.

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
