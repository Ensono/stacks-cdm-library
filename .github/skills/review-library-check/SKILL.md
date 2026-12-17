---
name: review-library-check
description: Review a CDM library Pester maintenance check for correctness, safety, and runner compatibility. Use when reviewing an existing or proposed reusable check or variant.
---

# Review a library check

## Inputs

Identify the check and variant, the proposed diff or files, and intended
behavior. Ask for missing context if it is needed to assess correctness.

## Workflow

1. Read the [runner orientation](../../../docs/runner-architecture.md), the
   relevant check and runner entry points, and the closest current example.
   Inspect client configuration where available to understand the contract;
   state any limitations if it is unavailable.
2. State the review scope and intended validation. Review without editing
   unless the engineer separately requests fixes.
3. Check Pester discovery and assertions, `parentConfiguration`, config
   fields and stage targets, dependencies and environment inputs, and
   check-variant selection. Consider missing or invalid inputs and whether
   failures produce useful diagnostics and flow through the runner to NUnit
   results and pipeline status.
4. Check for resource mutations, unsafe API access, secret exposure and
   sensitive data in examples or logs. Identify required companion client
   changes and whether the pipeline's library ref includes the implementation
   when that evidence is available.
5. Perform safe, targeted validation where practical. Do not execute against
   live resources without appropriate approval and access. There is no
   library-wide test command; state what was not run and why.

## Completion

Report actionable findings with file locations, impact and relevant evidence,
prioritized by severity. If none are found, say so and identify remaining
risks, assumptions and exact validation performed.
