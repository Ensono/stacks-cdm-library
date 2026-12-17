# CDM library guidance

- This repository owns the shared PowerShell runner, reusable Pester checks,
  functions and integration implementation. Client configuration and pipeline
  wiring belong in the configuration repository.
- Consult [runner orientation](../docs/runner-architecture.md) for execution
  contracts and validation limits. Inspect the closest existing check before
  changing behavior and preserve those contracts.
- Checks must be passive. Treat cloud/API access as read-only unless a
  separately approved task requires otherwise; the optional ADO work-item
  integration is a separate, write-capable operation.
- Never put credentials or sensitive data in code, fixtures, output or logs.
  Obtain secrets from environment variables or secure pipeline variables.
- Report exactly what was validated and what was not; do not claim a check is
  operational without verifying its runtime and pipeline behavior.
