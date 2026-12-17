# CDM library runner orientation

The CDM library supplies reusable checks and the shared execution path. The
[configuration repository](https://github.com/Ensono/stacks-configuration-driven-maintenance)
supplies client-specific configuration and pipeline orchestration. Its
[architecture](https://github.com/Ensono/stacks-configuration-driven-maintenance/blob/main/docs/architecture.md)
and [check quickstart](https://github.com/Ensono/stacks-configuration-driven-maintenance/blob/main/docs/add-maintenance-check.md)
describe the complete flow.

## Execution path

1. The client pipeline downloads the library at its configured ref and runs
   [`checks/Invoke-CDMCheck.ps1`](../checks/Invoke-CDMCheck.ps1) from the
   configuration repository's working directory. A local library change is
   not used by the pipeline until its configured ref contains that change.
2. The runner resolves the client `check.ps1` and `configuration.yml` using
   the check name and optional configuration variant. It validates both paths,
   parses `SKIP_UNTIL` using the configured date format and time zone, and
   skips future-dated checks. Otherwise it builds `parentConfiguration` and
   invokes the client script.
3. The client script can extend `parentConfiguration` with environment
   inputs and invoke [`checks/@check.ps1`](../checks/@check.ps1). This
   entry point first looks for a client-side `pester.ps1` in the check folder.
   Otherwise it requires a check variant and loads the matching library file
   under `checks/<check name>/<check variant>/pester.ps1`.
4. The Pester entry point passes `parentConfiguration` to a Pester container,
   writes NUnit XML in the client check directory and throws when the Pester
   run does not pass, including failed containers. The client pipeline
   publishes the result.

Configuration variants select client YAML and its pipeline variable template;
check variants select library implementations. They are separate concepts.
The [AKS compliance check](../checks/azure/azure_kubernetes_service/compliance/pester.ps1)
shows Pester discovery, stage-specific targets, module loading and assertions.
It authenticates to Azure and needs authorized cluster access to execute; do
not use live resources as the default local validation.

## Other entry points and validation

- [`powershell/functions/`](../powershell/functions/) contains shared helpers,
  including dependency installation and Azure authentication.
- [`integrations/ado/`](../integrations/ado/) implements the optional
  work-item integration. Creating a work item changes ADO state and is separate
  from running a passive check.
- There is no repository-wide test command. Individual checks may require
  PowerShell, Pester, other modules, external tools, credentials or target
  access. Inspect paths and configuration safely first; report unrun checks and
  do not execute against live resources without approval and appropriate access.
