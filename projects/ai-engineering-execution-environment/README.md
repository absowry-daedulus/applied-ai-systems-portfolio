# Isolated AI Engineering Execution — From Generated Code to Measured Results

> **Status (December 2026):** Initial functional acceptance reported passing on a personally owned Linux VM. Further qualification and artifact delivery work remain open.
>
> **Evidence:** Sanitized project acceptance records plus direct review of an exported successful execution log. The complete acceptance archives and isolation tests were not independently rerun for this case study.

## Problem

A plausible source-code listing is not proof that software works. An AI agent needs access to real compiler diagnostics, process results and artifacts, while avoiding unrestricted access to the host or unrelated project resources.

I designed an execution workflow that places the writable engineering environment inside a dedicated virtual machine, while preserving an explicit separation between model inference, engineering execution, and authoritative project state.

```mermaid
flowchart TD
    O[Human-defined objective and constraints] --> A[Local AI reasoner]
    A --> E[Isolated engineering workspace]
    E --> B[Build and execute]
    B --> F[Compiler and process feedback]
    F --> A
    B --> X[Source, logs and result artifacts]
    X --> V[Review and acceptance]
```

## Implemented capabilities

- Persistent Linux engineering guest using KVM; local model interaction through an existing chat and terminal integration.
- Source creation, compilation, execution, debugging and artifact packaging inside the guest.
- Asynchronous process monitoring and termination.
- Baseline/recovery boot and emulated UEFI testing.
- Scoped network/isolation checks and separation from unrelated production services.
- Evidence transfer and hash comparison rather than accepting a model's description of what it created.

## Initial acceptance

Two reasoning configurations were exercised against a small C programming task with an intentional compiler error. The acceptance reports document an initial failed build (exit 2), followed by a corrected build and successful program execution (exit 0). Both produced source/log archives that persisted across browser closure and reopening.

A separate read of the exported direct execution log confirmed that it records program stdout and execution exit status 0. This confirms the contents of that retained artifact, not the correctness of every calculation or a fresh program run.

Reported acceptance also covered baseline and recovery boot, simulated firewall failure and host reboot checks, scoped isolation, process control, and software-emulated EFI boot. These tests are limited to the tested conditions; they do not establish a security certification.

## Engineering lessons

The useful milestone is the closed feedback loop between a model's proposal and an actual executable result. The compiler is an external source of feedback rather than another model's opinion.

Artifact delivery was an implementation issue: transfer through the existing files interface plus local decoding and digest comparison worked as reported, while native download and broader workspace mapping required further qualification. A later, more difficult UEFI trial produced a compiled artifact but did not establish successful device enumeration or GPU initialization. That result remains a failure to meet the intended engineering objective, not a successful hardware implementation.

The next step is to couple this environment to independently graded tasks and bounded retries. See [objective AI engineering evaluation](../ai-engineering-evaluation/README.md).

This is independent, AI-assisted engineering research. The public case study excludes private source, host configuration, access details, and raw operational logs.
