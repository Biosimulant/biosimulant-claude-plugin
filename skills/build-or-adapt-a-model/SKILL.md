---
name: build-or-adapt-a-model
description: Find a published model to reuse, adapt a model in a private lab, or design a model from evidence. Use when the user wants to choose, build, or revise an executable model or plan its tests.
---

# Build or adapt a model

Inspect the connected server's available tools and schemas. Explain model choices and approval requests in plain English, with the relevant scientific detail.

Before recommending where a Lab workload should run, including when resuming a plan, read the current `biosimulant` skill with `skill_get` and follow its **Before starting work** guidance.

1. Clarify the scientific question, available data, and what the model needs to predict or explain. Check the user's existing lab before making a new one. When reusing a published model, inspect the exact release, inputs, outputs, units, assumptions, runtime, license, and attribution. Explain what can be reused and what needs to change.
2. For implementation, preserve source references and executable interfaces. Work in the correct private lab or copy, and preview the exact edits through the connected server. Apply them only under the current permission and approval rules. Test the behavior the user needs with real or clearly labeled example inputs. Report what was saved and which tests actually ran.
3. For a formal design request, use [Define what the model must do](references/requirements/workflow.md) to capture requirements and tests that could demonstrate them. Use [Plan how to build and test the model](references/technical-plan/workflow.md) when the requirements are approved. Keep templates and validation guidance with these steps. They are optional for ordinary modeling work.

Example: “Find a published model I can adapt for my question. Explain what it assumes and what I'd need to change.”

For Lab software preparation, read the live environment authoring topic. `runtime.setup` is a runner capability introduced in biosimulant 0.0.44: inline Python or an optional script via an argument list. Check support before starting compute, include setup in the approved revision, retain preparation errors, and keep input-dependent downloads in model execution. Setup remains code execution subject to plugin review.

External agents execute work through managed Lab runs. Standalone compute-session tools are not available. For dependency or environment debugging that requires an interactive terminal, explain the blocker and hand that step to the user in Studio’s internal terminal. Keep the working code and declared dependencies in an immutable Lab revision, then prepare a bounded managed run and follow its approval flow. Do not start paid standalone sessions or suggest refreshing the connector to recover retired tools.
