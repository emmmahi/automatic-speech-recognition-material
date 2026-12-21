---
title: "5. Whisper workflow on LUMI"
nav_order: 6
---

# 5.Whisper workflow on LUMI

This chapter has two parts. Sections 5.0-5.3 are a fine-tuning workflow on LUMI: you prepare a speech dataset, test a ready Whisper model on it, fine-tune the model on Finnish, and measure whether fine-tuning helped. Everything in this workflow, starting from how the data is prepared, is designed for training and scoring models. Section 5.4 is separate: it transcribes your own recordings with any model, ready or fine-tuned, and needs no data preparation.

![Diagram of the workflow](./assets/whisper-workflow.svg)
*Figure 5.1. Whisper workflow on LUMI. Diagram created with the help of Claude (Anthropic).*

## New to LUMI?

If you are new to LUMI here are some resources for you:

| Resource | What you will find there |
|---|---|
| [LUMI AIF onboarding materials](https://lumi-ai-factory.github.io/LUMI_AIF_Onboarding/#the-lumi-workflow) | LUMI AI Factory's onboarding material, including an overview of the typical LUMI workflow. |
| [LUMI Documentation](https://docs.lumi-supercomputer.eu/) | The official user guide: getting an account, logging in, storage, running batch jobs, and available software. Start here if you have never used LUMI. |
| [LUMI Training materials](https://lumi-supercomputer.github.io/LUMI-training-materials/) | Slides, recordings and exercises from LUMI courses, from introductory to advanced topics. |
| [LUMI AI Guide](https://github.com/Lumi-supercomputer/LUMI-AI-Guide) | A step-by-step guide to running AI and machine learning workloads on LUMI, such as setting up a Python environment and using GPUs. |


## Before you start

You need a LUMI account and a project with GPU resources, and you should know how to submit batch jobs. For more information access for eg. [LUMI AIF onboarding materials](https://lumi-ai-factory.github.io/LUMI_AIF_Onboarding/#the-lumi-workflow). The code is in the course repository: [LINK: repository URL]. Follow Step 0 of its README once to set up the Python environment. After that, every step below is one `sbatch` command, given from the repository's main folder.

| Step | Script | What it does |
|---|---|---|
| 0. Prepare data | `prepare_data.sh` | Downloads speech data and saves it in a format all scripts use |
| 1. Evaluate a ready model | `whisper/evaluate.sh` | Used to test a ready model on English data |
| 2. Fine-tune | `whisper/finetune_1gpu.sh` | Trains a model further on Finnish |
| 3. Compare models | `whisper/evaluate.sh` | Used to compare ready and fine-tuned model on Finnish |
| 4. Transcribe | `whisper/transcribe.sh` | Transcribes your own recordings. |

After data preparation, the steps can first be tried with `--quick`: a small part of the data, finished in minutes, with the same kind of output as a full run. Each job writes its log to the `logs` folder, and everything else goes to `/scratch/project_46200xxxx/asr-data/`.

## 5.0 Prepare data

The data is prepared for training and evaluation. Every recording needs a correct transcript, because training learns from it and the scores compare against it. Recordings are converted to 16 kHz mono, the format the models use, and clips longer than 30 seconds are left out, because Whisper can't be trained on longer ones. [Chapter 6](06-fine-tuning-asr-models.md) explains how to prepare your own data in the same way.

This workflow uses FLEURS, a free dataset of people reading Wikipedia sentences aloud, with the correct transcript of each recording. It has about 10 hours of speech per language, and we use two of its languages: English for testing a ready model (5.2), and Finnish for fine-tuning and comparing models (5.3–5.4). Each language is divided into three parts

- **train**: used for fine-tuning,
- **validation**: checked during fine-tuning to follow progress,
- **test**: used for comparing models. It is never used in training, so it shows how a model does on speech it has not heard.

The job downloads the data from Hugging Face and after preparation steps the data is saved to `asr-data/data/fleurs-en` and `asr-data/data/fleurs-fi`. Each part is saved as a Hugging Face dataset with one row per recording: the audio, the correct text, the language and the duration.

Later steps refer to the data by its name, e.g. `--data fleurs-fi`. The Whisper, Qwen3-ASR and Aitta code all read the same data, and you can open it in your own Python code with `datasets.load_from_disk`. Your own recordings can be prepared the same way if you have a transcript for each file (see `prepare_data.py`).

## 5.1 Evaluate a ready model

Before fine-tuning anything, test what a ready model can do. English is a good starting point, because Whisper was trained on far more English than Finnish.

```bash
sbatch whisper/evaluate.sh --data fleurs-en --quick \
--models openai/whisper-small

sbatch whisper/evaluate.sh --data fleurs-en \
--models openai/whisper-small
```

As you can see, the model is selected as a command line argument. For evaluation script, there is no default model.

The model transcribes the test sentences, and each transcript is compared with the correct text. The main score is the word error rate (WER), the share of words that are wrong: 0% is perfect, and 10% means about one word in ten is wrong. The character error rate (CER) does the same per character. Chapter [CHAPTER: Evaluating the output] explains the scores.

**Look at:** the table at the end of the log, and the results folder named there. It contains `summary.md` (the scores) and `side_by_side.tsv`, which shows each sentence with the correct text and the model's transcript; open it in Excel and sort by WER to see the worst sentences. Try the same command with `--data fleurs-fi` to see how much harder Finnish is for the same model. You can also experiment with different model versions.

## 5.2 Fine-tune

Fine-tuning continues a ready model's training with your own data, here the Finnish training sentences. [Chapter 6](06-fine-tuning-asr-models.md) explains how it works and how the settings affect the result and the GPU memory.

```bash
sbatch whisper/finetune_1gpu.sh --data fleurs-fi --quick

sbatch whisper/finetune_1gpu.sh --data fleurs-fi --model openai/whisper-small
```

As with the evaluation script, the model is selected using a command-line argument. For finetuning script there is default one if none is set as a argument: `openai/whisper-large-v3-turbo` and `openai/whisper-small` with `--quick`

The quick run trains for only 30 steps to show the process; the full run goes through the training data five times. For larger models there is also `finetune_8gpu.sh`, which uses a full node.

### Larger models and GPU memory

Larger models need more GPU memory. Each GPU has 64 GB, and if a run doesn't fit, it stops at the start of training with the error `torch.OutOfMemoryError: CUDA out of memory`. The main setting is `--batch_size`, the number of sentences each GPU processes at once (16 by default in the code). Lowering it reduces memory use. Try running with `--quick` to find a suitable batch size before full training:

```bash
sbatch whisper/finetune_1gpu.sh --data fleurs-fi –quick --model openai/whisper-large-v3 --batch_size 8
```

If the quick run finishes and saves its model, that batch size fits. [Chapter 6](06-fine-tuning-asr-models.md) explains why memory runs out, and how `--grad_acc` lets you train with a small batch size without changing the training result.


To train faster or for the largest models, `finetune_8gpu.sh` uses a full node (8 GPUs).

```bash
sbatch whisper/finetune_8gpu.sh --data fleurs-fi --model openai/whisper-large-v3 --batch_size 8
```

Each GPU gets its own copy of the model and a share of the sentences, so the training is faster, but the model must still fit on one GPU: use the batch size that worked in the quick run. This way of training is called data-parallel training (PyTorch DDP); the [LUMI AI Guide](https://github.com/Lumi-supercomputer/LUMI-AI-Guide/tree/main/05-multi-gpu-and-node#pytorch-ddp) explains how it works on LUMI. 


*Evaluation needs much less memory than training, but `evaluate.sh` also has `--batch_size` (16 by default) if a large model runs out of memory there.*

**Look at:** `loss` and `eval_wer` in the log should go down during training. The last lines give your model's name, e.g. `whisper-small-fi-finetuned`. The model is saved in `asr-data/models/whisper-small-fi-finetund/final`.

## 5.3 Compare models

The same evaluation script compares models when you give it several. Use the Finnish test set and give your fine-tuned model by its name:

```bash
sbatch whisper/evaluate.sh --data fleurs-fi \
--models openai/whisper-small whisper-small-fi-finetuned
```

Both models transcribe the same test sentences, so the scores are directly comparable. If the fine-tuned model has a clearly lower WER and CER, fine-tuning helped; `side_by_side.tsv` shows which errors disappeared. You can add more models to the comparison, e.g. `openai/whisper-large-v3-turbo`.

> Remember that FLEURS is read Wikipedia text. A model fine-tuned on it is not necessarily better on spontaneous speech or your own recordings, so test on data that resembles what you will really transcribe.

## 5.4 Transcribe your own recordings

Steps 5.1–5.3 use recordings that have correct transcripts, so the models can be scored. To transcribe recordings that have no transcripts, copy them to a folder on `/scratch` and use `transcribe.sh` with any model, including your fine-tuned one:

```bash
sbatch whisper/transcribe.sh --audio /scratch/project_xxx/$USER/my_audio/ --model whisper-small-fi-finetuned
```

Recordings can be in any common format and of any length. Transcribing doesn't need the data preparation of 5.0: any recording, in any common format and of any length, can be transcribed as it is.

Whisper listens to 30 seconds at a time, so longer recordings are transcribed in parts and the text is joined automatically. The transcripts are saved as text files in `asr-data/transcripts/`. Without correct transcripts there is no WER, so judge the quality by reading the transcripts and listening to parts of the recordings ([chapter 7](07-evaluating-the-output.md)).

## The same steps with Qwen3-ASR

Qwen3-ASR is an open speech recognition model built on a large language model (see [chapter 6](06-fine-tuning-asr-models.md)). The `qwen` folder has the same scripts with the same options, so replace `whisper/` with `qwen/` and use Qwen model names, e.g. `--models Qwen/Qwen3-ASR-1.7B`. The prepared data and the result files are the same, so Whisper, Qwen3-ASR and Aitta ([chapter 4](04-02-whisper-on-aitta.md)) can all be compared on the same test set.
