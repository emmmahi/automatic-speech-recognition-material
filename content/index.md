---
title: "Home"
nav_order: 1
---

# Automatic Speech Recognition


These pages are a practical guide to automatic speech recognition (ASR), the process of converting recorded speech into text. There are many ASR models, from open models such as Whisper, Qwen3-ASR and wav2vec2 to commercial services. This material focuses on **Whisper**, OpenAI's open-source model, because:

- Whisper is one of the most widely used ASR models
- Whisper supports about 100 languages, including Finnish, in a single model
- Whisper comes in several sizes, from fast and light to highly accurate
- Whisper is available in many environments, including CSC's services (Aitta and Sensitive Data Desktop) and usable in LUMI

This material is for researchers, students, educators, and companies working with interviews, meetings, lectures, customer calls, or other recorded speech. No programming is needed for the first chapters; the later ones show how to process large amounts of audio and fine-tune models on LUMI.

The hands-on parts use example code from [ADD:repository name](repository-URL): ready-made scripts for transcribing, comparing, and fine-tuning models on LUMI. Chapter 5 explains how to use it.

## Content overview

1. **[Introduction to automatic speech recognition](01-introduction-to-asr.md)** – What automatic speech recognition is, and a short introduction to Whisper.
2. **[Common use cases for ASR](02-common-use-cases-for-asr.md)** – Typical uses of speech recognition in healthcare, media, research, education, and archives.
3. **[Choosing a Whisper model](03-00-choosing-a-whisper-model.md)** – How the Whisper model sizes differ, and how to choose one that fits your purpose.
4. **[Using Whisper in different environments](04-00-using-whisper-in-different-environments.md)** – How to use Whisper on your own computer, through Aitta, Hugging Face, and in Sensitive Data Desktop for confidential recordings. Using LUMI is covered in the next part.
5. **[Whisper workflow on LUMI](05-whisper-workflow-on-lumi.md)** – A complete hands-on workflow on LUMI: prepare data, test a ready model, fine-tune it on Finnish and compare the results. *Requires a LUMI project.*
6. **[Fine-tuning ASR models](06-fine-tuning-asr-models.md)** – When fine-tuning helps, how ASR models relate to large language models, and how the training settings affect the results.
7. **[Evaluating the output](07-evaluating-the-output.md)** – How to review a transcript, recognize the types of errors that matter for your purpose, and compare models with simple error rates.

See also the [Glossary](glossary.md) for key terms.
