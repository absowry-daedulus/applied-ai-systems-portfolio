# Automated Inference Optimization — Controlled Parameter Screening

> **Status (December 2026):** Implemented and exercised; first screening campaign completed. Follow-up experimental design and long-workload qualification remain open.
>
> **Evidence:** Sanitized measurements from an actual local campaign export. The export was inspected during project review; results have not been independently rerun.

## Problem and approach

A local model's useful performance depends on the interaction of runtime, memory placement, batching, context, quantization and speculative decoding. Manual tuning is slow, hard to reproduce and prone to selecting an attractive isolated result.

I developed an AI-assisted optimization workflow that screens compatible configurations against a saved reference, records runtime measurements and recommends reviewable presets for different objectives. An operator can apply overrides without automatically replacing the established baseline.

The implementation reuses installed inference benchmarking and telemetry rather than inventing a separate inference engine.

## First campaign — December 6, 2026

- NVIDIA RTX 4080, 16 GB VRAM; Windows host with 32 GB RAM.
- Quantized 35B mixture-of-experts model; llama.cpp CUDA runtime.
- 17 measured configurations, two repetitions each; one incompatible context trial skipped.
- Identical 4,096-token prompt, fixed seed, 48 generated tokens per sample; reported prompt cache reuse zero.
- Allocated context was 128,000 tokens for measured trials; that is not evidence of successful inference at the full allocation.

### Selected measurements

All rates are tokens/second. Means are arithmetic means of the two reported rates, not total tokens divided by total elapsed time.

| Configuration | Prefill 1 | Prefill 2 | Mean prefill | Mean decode |
|---|---:|---:|---:|---:|
| Reference: batch 512 / microbatch 128 | 660.31 | 1,142.74 | 901.53 | 63.08 |
| Candidate: batch 1,024 / microbatch 512 | 1,012.55 | 2,828.50 | 1,920.53 | 71.17 |
| Expert cache 1,024 MiB candidate | 677.50 | 1,107.94 | 892.72 | 73.40 |
| MTP draft depth 2 | 686.18 | 1,145.84 | 916.01 | 72.52 |

The batching candidate improved observed arithmetic mean prefill by approximately **113%** and mean short-run decode by approximately **13%**. Both batch variables changed together, so neither can be assigned isolated causality.

## What the measurements taught us

Every measured configuration had a faster second prefill sample despite zero reported prompt-cache reuse. Runtime initialization, residency or other order effects are possible explanations, not established causes.

The automated recommendation rule was deliberately conservative: the slower candidate sample had to exceed the faster reference sample by more than 3%. The promising batching candidate did not clear that rule and was therefore not recommended automatically for prefill. This is a useful distinction between a measured improvement and evidence robust enough to change a default.

A later interactive workload showed approximately 708 prefill and 65.8 decode tokens/s with the candidate batching settings; its different prompt and tool context make it unsuitable as a matched causal comparison. The operator subsequently saved the candidate batching configuration.

## Next experiment

Separate first-run from steady-state performance; interleave candidate/reference order, increase repeats and preserve raw timings. Test representative prompt lengths and longer generations, measure memory pressure, then evaluate actual engineering task completion and cost per validated deliverable.

The goal is not a maximum token rate. It is a reliable configuration that improves useful work under resource constraints. No globally optimal setting, long-context stability or engineering-quality improvement is established by this campaign.

Related: [local inference platform](../local-ai-inference-platform/README.md) and [objective engineering evaluation](../ai-engineering-evaluation/README.md).
