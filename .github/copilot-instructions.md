# CDM library guidance

- This repository owns the shared PowerShell runner, reusable Pester checks,
  functions and integration implementation. Client configuration and pipeline
  wiring belong in the configuration repository.
- Start with [runner orientation](../docs/runner-architecture.md) and inspect
  the closest existing check before changing behavior. The AKS compliance
  check is an end-to-end example; follow its `parentConfiguration` and
  discovery patterns where applicable.
- Preserve runner contracts: configuration and variant selection, skip
  handling, NUnit results and failure reporting. A client-side `pester.ps1`
  takes precedence over a library variant.
- Checks must be passive. Treat cloud/API access as read-only unless a
  separately approved task requires otherwise; the optional ADO work-item
  integration is a separate, write-capable operation.
- Never put credentials or sensitive data in code, fixtures, output or logs.
  Obtain secrets from environment variables or secure pipeline variables.
- There is no repository-wide test command. Check-specific execution may need
  PowerShell modules, external tools, credentials and target access. Report
  exactly what was validated and what was not; do not claim a check is
  operational without verifying its runtime and pipeline behavior.
