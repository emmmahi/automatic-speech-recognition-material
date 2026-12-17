---
title: "4. Using Whisper in different environments"
nav_order: 5
---

# 4. Using Whisper in different environments

One of Whisper's strengths is its flexibility. Unlike some speech-to-text tools that are tied to a specific platform or service, Whisper can be accessed through several different environments. These environments vary in their ease of use, available features, computational resources, and access requirements, allowing users to select an approach that best suits their needs.

> **Note:** Some environments, like local installations and many web-based services, can be accessed directly. Others may require additional prerequisites such as a CSC user account, a CSC project, or access to specific computing environments like LUMI. Take note of this when choosing an environment.

**Whisper can be used in several ways:**

- [Locally on a personal computer](04-01-running-whisper-locally.md)
- [On Aitta](04-02-whisper-on-aitta.md) – LUMI AI Factory's AI inference platform
- [Through web-based services](04-03-web-based-services.md) like Hugging Face
- [On CSC's Sensitive Data Desktop](04-05-whisper-on-sensitive-data-desktop.md)
- On high-performance computing systems such as LUMI (see [chapter 5](05-whisper-workflow-on-lumi.md))

Although the underlying speech recognition model remains the same, the user experience and available functionality may differ depending on the environment.

**Quick summary of Whisper environments**

| Environment | Best suited for | What you need to get started |
|---|---|---|
| [Your own computer](04-01-running-whisper-locally.md) | Full control over the transcription process; audio files remain on your own computer | Python, a Whisper installation, and an audio file to transcribe |
| [Aitta](04-02-whisper-on-aitta.md) (AI inference service) | Quickly testing Whisper, running Whisper through a web service or API, and using Whisper in your own applications without local GPU resources | A LUMI project and an access token |
| [Hugging Face](04-03-web-based-services.md) (web-based service) | Trying Whisper without installing software and experimenting with different models and settings | A web browser and an audio file |
| [Sensitive Data Desktop](04-05-whisper-on-sensitive-data-desktop.md) | Processing recordings that contain sensitive or personal data in a secure environment | A CSC project with SD Desktop and SD Connect enabled |
| [LUMI supercomputer](05-whisper-workflow-on-lumi.md) (chapter 5) | Large amounts of audio, comparing models, automated workflows, and fine-tuning | A LUMI project, access to computing resources, and basic command-line skills |
