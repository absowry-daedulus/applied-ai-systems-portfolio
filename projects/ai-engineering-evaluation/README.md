# Objective AI Engineering Evaluation — Graded Mission Pilot

> **Status (December 2026):** Offline pilot reported qualified. Live local-model acceptance is pending.
>
> **Evidence:** This entry summarizes the retained pilot acceptance report. The full pilot archive and underlying tests were not accessible for independent inspection in this review. These are attributed offline fixture results, not demonstrated live-model performance.

## Problem

Engineering agent evaluation should measure whether a deliverable satisfies an objective, not whether its explanation sounds convincing. We need a reproducible trial lifecycle, an independent verifier and explicit rules for preserving evidence after failure, timeout or cancellation.

## Pilot design

The research pilot integrates the existing open-source Harbor trial lifecycle with the separately managed engineering VM environment. Provisioning, recovery, archival and reset remain operator-controlled. The chat interface and inference platform are not replaced.

```mermaid
flowchart LR
    T[Task and acceptance criteria] --> R[Bounded trial]
    R --> A[Candidate artifact]
    A --> V[Independent verifier]
    V --> E[Result and evidence archive]
    E --> D[Operator-controlled recovery or reset]
```

The verifier judges the executable artifact against the task checks. Failed or cancelled trials are evidence, not results to erase.

## Reported offline acceptance

| Fixture | Reported outcome |
|---|---|
| C programming task with intentional compiler failure | Corrected executable passed 4/4 checks in a separate emulated guest. |
| Deliberately defective executable | Passed only 1/4 checks and was rejected. |
| Timeout and cancellation | Owned fixture process terminated; evidence retained. |
| Copy-on-write VM lifecycle | Eight tests passed, including blocking reset after archive failure and restoration recovering a sentinel. |
| Reduced UEFI task | Submitted EFI binary booted in QEMU/OVMF and emitted the expected fixture marker. |

The offline trials used scripted model responses and a simulated terminal interface. Fixture token counters are not model measurements. The acceptance report notes that a live inference health endpoint responded, but no live model generation or live reset was attempted as part of this pilot.

## Next qualification gate

Run a real local model against the existing terminal integration and a disposable, operator-approved engineering environment. Measure elapsed time, actual generation/usage, independent acceptance results and recovery behavior. Compare matched tasks across reasoning configurations. Preserve rejected outputs, distinguish fixture metrics from live measurements, and avoid treating a model's self-reported success as an acceptance result.

The objective is **cost and time per independently validated engineering deliverable**, not maximizing agent activity or token throughput.

Related: [isolated engineering execution](../ai-engineering-execution-environment/README.md) and [automated inference optimization](../automated-inference-optimization/README.md).
