---
title: "3. Choosing a Whisper model"
nav_order: 4
---

# 3. Choosing a Whisper model

One of the most important decisions when using Whisper is selecting an appropriate model size. Whisper is available in several models: [Tiny](03-01-tiny.md), [Base](03-02-base.md), [Small](03-03-small.md), [Medium](03-04-medium.md), [Large-v2](03-05-large-v2.md), and [Large-v3](03-06-large-v3.md). Some implementations also provide [Turbo](03-07-turbo.md), a speed-optimized variant of the large-model family. These models differ in their computational requirements, processing speed, transcription quality, and the way they represent spoken language.

Model selection affects more than transcription accuracy alone. Different Whisper models can produce noticeably different transcripts from the same recording. Smaller models are generally more prone to recognition errors, while larger models tend to generate cleaner and more readable transcripts. However, larger models often achieve this by omitting repetitions, hesitations, filler words, and other characteristics of spontaneous speech.

> **The most accurate transcript is not always the most suitable transcript for a particular purpose.**

For example, a model that produces excellent captions or meeting minutes may not be the best choice for linguistic research, where preserving spoken language phenomena can be more important than maximizing readability. Similarly, a model that produces the highest transcription quality may require substantially more computational resources than a smaller alternative. Whisper's model families differ substantially in size, ranging from Tiny (39 million parameters) to Large-v3 (approximately 1.55 billion parameters). These differences affect both resource requirements and transcription output quality.

## Quick model comparison

| Model | Speed | Resources | Accuracy | Spoken-language preservation | Best suited for |
|---|---|---|---|---|---|
| [Tiny](03-01-tiny.md) | Very high | Very low | Lower | High | Testing, draft transcripts |
| [Base](03-02-base.md) | High | Low | Lower | High | Lightweight transcription tasks |
| [Small](03-03-small.md) | Moderate | Low–Moderate | Medium | High | General-purpose transcription |
| [Medium](03-04-medium.md) | Moderate | Moderate | Medium–High | Moderate | Research and qualitative analysis |
| [Large-v2](03-05-large-v2.md) | Lower | High | High | Moderate–Low | Captions, accessibility materials |
| [Large-v3](03-06-large-v3.md) | Lower | Very high | Highest | Low | Highly readable transcripts |
| [Turbo](03-07-turbo.md) | High | Moderate–High | High | Low | Large-scale transcription workflows |

For guidance on which model to pick, see [Recommendations](03-08-recommendations.md).