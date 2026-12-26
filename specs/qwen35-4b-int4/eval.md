# Qwen3.5-4B compression on a DGX Spark

Can 4-bit text weights retain at least 95% of the teacher's multiple-choice
accuracy overall and at least 90% in each suite? Does training a small
correction help?

## Run

Use [TT 0.36.0](https://github.com/tunedtensor/TT/releases/tag/v0.36.0) or later, uv and a local BF16-capable CUDA GPU.
See the [dataset card](dataset-card.md) and [published checkpoint](model-card.md).
From the folder containing this file, run

```sh
tt pipeline run
```

Use `--dry-run` to preview, `--output ./new-run` to choose a new directory
or `--json` for machine-readable results. TT installs its locked runtime
and retrieves any missing public inputs. No separate scripts are required.
The default run folder is under `.tuned-tensor/compression-runs` in the
working directory. Open `report.json` and compare `combined.bf16`,
`combined.packed` and `combined.distilled`. Check per-suite retention
and `distilled.vs_packed` before deciding whether to use distillation.

## Original experiment

| Text weights | Disk size | First 1,000 | Second 1,000 | Accuracy | Retained |
| --- | ---: | ---: | ---: | ---: | ---: |
| BF16 | 8.412 GB | 777 | 786 | 78.15% | 100% |
| 4-bit | 2.373 GB | 767 | 765 | 76.60% | 98.02% |
| 4-bit plus rank-8 correction | 2.403 GB | 774 | 766 | 77.00% | 98.53% |

Both compressed variants met the pilot targets. The correction fixed 29
answers and lost 21 against the packed control. The net eight answers
gave a two-sided exact McNemar p-value of 0.322. This provides little
evidence for a consistent improvement. Set `distillation` to `null`
to test quantization alone.

We used a [Qwen3.5-4B checkpoint](https://huggingface.co/Qwen/Qwen3.5-4B/tree/851bf6e806efd8d0a36b00ddf55e13ccb7b8cd0a)
and the same text parameter count for all variants. We packed large
matrices in groups of 64 with a fitted scale and offset. The original
teacher and packed weights stayed frozen during 96 steps of next-token
self-distillation. We used 49,152 training tokens and selected the best
checkpoint on 2,048 separate validation tokens. Training allocated 26.3 GB
of CUDA tensors, plus host memory and runtime overhead.

## Limits

The loader decodes the experimental packed format to BF16 for inference.
This measures on-disk weight size and multiple-choice accuracy. It cannot
establish packed inference speed, memory savings, conversational quality
or tool use. The student excludes the vision tower. The full source model
takes about 9.34 GB and the complete student bundle about 2.42 GB.
TT keeps model and dataset files local. Respect the original licenses and
access terms for every input. This example distributes no weights or rows.

## What happened when we ran it again

The experimental CLI ran the bundled spec on the same Spark with a
verified cached base and freshly fetched input rows. It completed the
96-step training and both samples in about 14 minutes with the runtime
already cached. All eight ordered sample hashes matched the original.

| Variant | Original | CLI repeat | Questions that switched between right and wrong |
| --- | ---: | ---: | ---: |
| BF16 | 78.15% | 78.15% | 0 |
| 4-bit | 76.60% | 76.60% | 0 |
| 4-bit plus correction | 77.00% | 76.55% | 29 |

We got exactly the same 4-bit file both times, down to the last byte.
Training the correction again with the same seed gave us a different
result. It fixed 25 answers and got 26 wrong that the 4-bit model had
answered correctly. That left us with 1,531 right, one fewer than we
got by stopping after quantization.

For this workload we'd keep the 4-bit file and skip the extra training.
Both runs used the same Spark and questions. If you try it on another
machine, we'd be interested in your GPU and the three scores TT prints
at the end.
