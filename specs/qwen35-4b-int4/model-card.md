# Qwen3.5-4B TT INT4 KD

[Try the published checkpoint on Hugging Face](https://huggingface.co/tunedtensor/Qwen3.5-4B-TT-INT4-KD).
It contains the original 4-bit weights, rank-8 learned correction,
tokenizer, configuration and training metrics. The model page provides
instructions for generation without running training or loading the teacher.

The input was [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B/tree/851bf6e806efd8d0a36b00ddf55e13ccb7b8cd0a)
under Apache 2.0. The text-only student keeps 4.206 billion text parameters.
Vision and auxiliary weights are excluded. TT reconstructs BF16 for inference.
Use the [TT 0.36.0 loader](https://github.com/tunedtensor/TT/blob/v0.36.0/training/adapter/src/compression_codec.py)
for this custom format. It cannot be opened as a standard GGUF file or
loaded directly with Transformers.

The published checkpoint scored 77.00% on 2,000 multiple-choice questions.
A separate training repeat scored 76.55%. The 4-bit control scored 76.60%
in both trials. See [the experiment](eval.md) for details and limitations.
