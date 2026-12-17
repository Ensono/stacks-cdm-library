---
name: create-library-check
description: Create or extend a reusable CDM library Pester check. Use when implementing shared maintenance assertions, check variants, or their configuration contract.
---

# Create a library check

## Inputs

Identify the check and variant, desired assertions, target and configuration
shape, required environment inputs, and available validation. Ask for any
missing decisions that affect behavior or access.

## Workflow

1. Read the [runner orientation](../../../docs/runner-architecture.md) and
   inspect the closest current check, shared helpers and runner contract. The
   [AKS compliance check](../../../checks/azure/azure_kubernetes_service/compliance/pester.ps1)
   is one example, not a mandatory template.
2. State the intended files and validation. Identify any client configuration
   or pipeline changes separately; do not silently implement client wiring
   here.
3. Implement or extend the reusable Pester check using the existing
   `parentConfiguration`, discovery, dependency and variant conventions.
   Define required configuration and environment inputs, meaningful
   assertions and safe diagnostics. Keep checks passive and secrets out of
   source, examples, fixtures and output.
4. Update relevant library documentation or synthetic examples for the
   contract. Identify companion client changes and the library ref they will
   need; do not assume a local library change is available to the pipeline.
5. Validate structure and behavior with the safest available targeted checks.
   There is no library-wide test command. Do not execute against live
   resources without appropriate approval and access; report missing tools,
   credentials or infrastructure rather than claiming validation succeeded.

## Completion

Summarize files changed, inputs and companion changes required, exact
validation performed and results, and any unverified runtime or pipeline
behavior.
