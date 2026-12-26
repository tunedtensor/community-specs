# Muse Glimmer 1.5 30B Q4_K_M

[Download the GGUF from TunedTensor](https://huggingface.co/tunedtensor/Muse-Glimmer-1.5-30B-GGUF) and run it with a recent llama.cpp build that supports Muse Glimmer. You can skip installing TT.

```sh
llama-cli -hf tunedtensor/Muse-Glimmer-1.5-30B-GGUF:Q4_K_M -c 4096
```

If you already downloaded the file, run

```sh
llama-cli -m Muse-Glimmer-1.5-30B-Q4_K_M.gguf -c 4096
```

TT used [Meta’s BF16 checkpoint](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/tree/4bc2b4050e6e7ea0d989131dbe55d7eb5b1a72aa) under Apache 2.0. See the [upstream usage policy](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/4bc2b4050e6e7ea0d989131dbe55d7eb5b1a72aa/USAGE_POLICY.md).

The GGUF contains mixed-precision Q4_K_M weights, the tokenizer and a text-only chat template for system, user and assistant messages. It omits vision and tool calling. The runtime needs additional memory for context and working buffers. See [the comparison](eval.md) for scores and reproduction instructions.
