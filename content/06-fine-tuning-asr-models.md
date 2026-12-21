---
title: "6. Understand fine-tuning ASR models"
nav_order: 7
---

# 6. Understand fine-tuning ASR models

This chapter explains how speech recognition models relate to large language models (LLMs), when fine-tuning helps, and how the training settings affect the result and the GPU memory.

For working code, see [Chapter 5](05-whisper-workflow-on-lumi.md): it finetunes Whisper on the Finnish FLEURS data on LUMI, using the scripts in the [course repository](ADD-LINK).


## 6.1 ASR models and LLMs

Speech recognition models are built from the same parts as LLMs: transformer networks that write text one token (a word or part of a word) at a time. The difference is that ASR model writes down what is said in an audio recording, while an LLM continues a text prompt.

Whisper has an encoder that turns 30 seconds of audio into numerical representations, and a decoder that writes the transcript like a small language model. Qwen3-ASR connects an audio encoder to a full Qwen3 language model, which then writes the transcript as if answering a prompt.

ASR models are much smaller than most LLMs (0.2 to 2 billion parameters), and their quality is easier to measure: there is one correct transcript to compare with. Like LLMs, they can hallucinate, typically by writing text during silence or noise, or repeating a phrase. Fine-tuning works the same way for both, and the course scripts use the Hugging Face Trainer, which is also common for LLMs.

## 6.2 When fine-tuning helps

Fine-tuning is worth trying when your recordings differ from what general models handle well: special vocabulary, dialects or accents, difficult recording conditions, or specific writing conventions. You need recordings with exact transcripts; even a few hours can help.

With little data, the model can start **overfitting**: it memorises the training sentences instead of learning something general, and may also get worse at other things, such as other languages. That is why the validation data is checked during training, and why the final judgement is always made on the test data.

## 6.3 Training settings and GPU memory

Training goes through the data in small batches. For each batch, the model's transcripts are compared with the correct ones (the **loss**) and the model's weights are adjusted slightly. One pass over all training data is an **epoch**.

The most common problem is running out of GPU memory; each LUMI GPU has 64 GB. The memory holds two things:

1. **The model and its training state**, about 16 bytes per parameter: about 4 GB for whisper-small and 25 GB for whisper-large-v3. This is fixed by the model size.
2. **The intermediate results of processing the batch.** This grows with the batch size, and Whisper pads every recording to 30 seconds, so each sentence takes a fair amount of memory.

| Setting | Effect |
|---|---|
| `--batch_size` | Sentences per GPU at once. The main memory setting: lower it if the run does not fit. |
| `--grad_acc` | Combines several batches into one update. Gives the effect of a larger batch without more memory. |
| Number of GPUs | With `finetune_8gpu.sh`, each of the 8 GPUs has a full copy of the model: faster, but the memory needed per GPU stays the same. |
| `--lr` | How big each update is. Too high and the model forgets what it knew; fine-tuning uses small values such as `1e-5`. |
| `--epochs` | How many times the data is gone through. Too many on small data leads to overfitting. |

The number of sentences behind each update is the **effective batch size**:

```text
effective batch = batch size per GPU x grad_acc x number of GPUs
```

**Example:** fine-tuning whisper-large-v3 on 8 GPUs with the default batch size of 16 runs out of memory at the first step. With `--batch_size 4` it fits **[TO CHECK: peak memory]**. The effective batch drops from 128 to 32, which suits the small FLEURS data better anyway: about 85 updates per epoch instead of 21. Add `--grad_acc 4` to keep the original effective batch without using more memory.

> **Tip:** Because the memory per GPU is the same on 1 and 8 GPUs, you can find a batch size that fits with short `--quick` runs on a single GPU. If even small batches do not fit, **gradient checkpointing** saves memory by recomputing intermediate results, at the cost of slower training.
