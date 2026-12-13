# Small open-weight models (e.g. Qwen4-35B-A3B)

| Field | Value |
| --- | --- |
| Ring | Trial |
| Category | AI / models |
| Maturity | Qwen4-35B-A3B released 2026-12-04, Apache 2.0 |
| First discovered | 2026-12-13 |
| Last evaluated | 2026-12-13 |
| Previous ring | new |
| Score | 7.1 (rel 6 · tech 8 · arch 7 · pract 7 · innov 8 · momentum 7) |
| Confidence | Medium (benchmarks self-reported) |

## Description
Mixture-of-experts models that activate a small fraction of parameters per token (≈3B for "A3B"). Qwen4-35B-A3B uses hybrid attention: 30 of 40 layers Gated DeltaNet (linear attention), 10 layers Qwen Sparse Attention; native 1,048,576-token context; text, image and video input. Raschka notes the "35B" includes a 20B n-gram table.

## Benefits
Local/private inference; near-zero marginal cost; 4.8x faster generation than dense Qwen3.8-27B and 2.5x faster prompt processing on a DGX Spark (Raschka, independent measurement).

## Limitations
32.5 GiB peak memory in Raschka's test (lazy mode saves 10.9 GiB at 3.5–5% speed cost). Trails larger models on hard coding (Qwen's chart: FrontierCode-AA 2.0 16.1 vs 27.1 for Flash-Next; self-reported).

## Alternatives
Frontier APIs; Gemma-family; hosted open-weight endpoints; task-specific small models (e.g. Grafana Gavel-1 Flash for agent judging).

## Adoption risks
Hosting burden; self-reported benchmarks; licence review for each model.

## Relevance to Felipe's context
Medium: internal tools where data must stay in-house; teaches model routing (Radar Vol. 35 theme "Beyond frontier models").

## Recommended action
Experiment #6 (local vs frontier PR summaries with an eval set).

## Evidence and references
- https://sebastianraschka.com/blog/2026/good-morning-qwen4.html (2026-12-04)
- https://huggingface.co/Qwen/Qwen4-35B-A3B
- https://www.marktechpost.com/2026/12/04/alibaba-qwen4-35b-a3b-open-weight-moe-1m-context/ (secondary)

## Evaluation history
- 2026-12-13: initial evaluation → Trial.
