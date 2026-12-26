# Public inputs

The training data is the train split of
[mlabonne/harmless_alpaca](https://huggingface.co/datasets/mlabonne/harmless_alpaca).
TT deduplicates the text prompts, shuffles them with seed 42 and reserves
the first 512 prompts as a validation pool before packing. The original
run used 2,872 training and 119 validation prompts. No benchmark answers
are used for fitting or checkpoint selection.

| Evaluation source | Config | Split |
| --- | --- | --- |
| [allenai/ai2_arc](https://huggingface.co/datasets/allenai/ai2_arc) | ARC-Challenge | test |
| [allenai/winogrande](https://huggingface.co/datasets/allenai/winogrande) | winogrande_xl | validation |
| [Rowan/hellaswag](https://huggingface.co/datasets/Rowan/hellaswag) | default | validation |
| [cais/mmlu](https://huggingface.co/datasets/cais/mmlu) | all | test |

TT verifies the ordered contents of all five inputs against the digests
in the compression runtime. It records the digests in `report.json`.
Each suite contributes 250 questions to each of two samples. The first
uses seed 42. The second uses seed 2026 and excludes first-sample prompts
within each suite. TT scores answer choices with the static multiple-choice
scorer. The report includes ordered question hashes and a correctness string
for each model, sample and suite. Compare the hashes before pairing results
across runs.
