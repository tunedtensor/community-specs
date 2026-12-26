# Tuned Tensor Community Specs

Free, open-source Tuned Tensor spec files for small specialist language models.

This repository is intentionally simple. Each example is centered on one file:

```text
tunedtensor.json
```

For specialist training, that JSON file is the behavior spec. It contains the task description, system prompt, guidelines, constraints, examples, and base model.

Optional notes can sit beside the spec when they are useful:

- `dataset-card.md`
- `model-card.md`
- `eval.md`

## Compression experiments

[Muse Glimmer 1.5 30B Q4_K_M](specs/muse15-30b-gguf/eval.md) exports a standalone GGUF and compares its answers in llama.cpp with the BF16 original. [Download the GGUF](specs/muse15-30b-gguf/model-card.md) to run it without TT.

```sh
tt pipeline run --spec specs/muse15-30b-gguf/tunedtensor.json
```

[Qwen3.5-4B INT4 with optional distillation](specs/qwen35-4b-int4/eval.md)
uses the experimental compression engine in TT 0.36.0. On a local
BF16-capable CUDA GPU with uv installed, run

```sh
tt pipeline run --spec specs/qwen35-4b-int4/tunedtensor.json
```

Add `--dry-run` to preview the work. See [the model card](specs/qwen35-4b-int4/model-card.md)
to try the published weights without training.

## Template

Start from the simple template:

```bash
cp -R template specs/my-new-spec
```

Then edit `specs/my-new-spec/tunedtensor.json`. The optional cards can be deleted if you do not have a public dataset, model, or eval yet.

## Use A Spec

Copy a spec locally:

```bash
cp specs/email-safety-triage-qwen2b/tunedtensor.json ./tunedtensor.json
tt validate tunedtensor.json
```

Then edit the JSON for your own task, examples, labels, or base model.

## Validate Specs

Run the same check used by CI:

```bash
scripts/validate-specs.sh
```

## Add A Spec

Add a folder under `specs/` with:

```text
tunedtensor.json
dataset-card.md
model-card.md
eval.md
```

Only `tunedtensor.json` is required. The notes are helpful when a public dataset, model, or evaluation exists.

Before opening a PR, read [CONTRIBUTING.md](CONTRIBUTING.md). Do not commit model weights, private datasets, API keys, tokens, or `.env` files.

## License

The repository content is licensed under the MIT License unless a file says otherwise. Linked datasets, base models, and fine-tuned models keep their own licenses.
