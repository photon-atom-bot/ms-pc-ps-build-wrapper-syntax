---
name: ms-pc-ps-build-wrapper-syntax
description: Use when changing, reviewing, or diagnosing this repository’s `ps-build-wrapper-syntax` validator, upstream workflow/source pins, or syntax-check documentation.
---

# Microsoft PC Build Wrapper Syntax Consumer

Use this skill for work in `photon-atom-bot/ms-pc-ps-build-wrapper-syntax`. This is a dedicated consumer of one pinned upstream validation, not the source implementation. Its validator ID is `ps-build-wrapper-syntax`; the upstream PowerShell parser checks the syntax of `powershell/Build-And-Test.ps1`, the wrapper that coordinates solution restore, build, and test commands.

## Workflow

1. Read `README.md` and `.github/workflows/validate-upstream.yml` first. Confirm the validator ID, upstream workflow reference, and source revision before proposing changes. Keep changes limited to this consumer unless the task explicitly concerns upstream source.
2. If intentionally upgrading upstream, update the reusable-suite and source revision pins together, then make sure the README describes the resulting references. Do not silently change the validator’s scope or mask upstream failures.
3. For syntax-validator changes, use the documented PowerShell 7 (`pwsh`) parser check against the pinned upstream `Build-And-Test.ps1` when that source revision is available. The documented check uses `System.Management.Automation.Language.Parser.ParseFile` and exits nonzero on parser errors. Report an unavailable source or PowerShell executable rather than substituting an unverified command.
4. Keep verification syntax/static. Do not run `dotnet restore`, `dotnet build`, or `dotnet test` as proof of this validator, and do not claim that parsing establishes runtime correctness or successful builds/tests. This repository documents no dedicated test file.
5. If a task explicitly asks about benchmarks or performance, do not launch expensive or hardware-affecting workloads unless explicitly authorized; the documented syntax check is not a benchmark.

## Boundaries and reporting

Do not duplicate or patch the upstream implementation from this consumer repository, infer undocumented APIs or behavior, or describe parser validation as execution of the wrapper. In reports, identify the files/revisions examined, the exact static check performed (if any), and its observed result. State clearly when a result is only syntax validation, when an upstream revision was unavailable, or when no validation was run. The repository README is the basis for these scope statements; expand investigation only when the task requires it.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
