---
title: "Recommendations"
parent: "3. Choosing a Whisper model"
nav_order: 8
---

# Recommendations for model selection

There is no single Whisper model that is best for every task. The most suitable model depends on the intended use of the transcript, available computational resources, desired processing speed, and whether preserving spoken language features is important.

**When selecting a model**

- Choose **[Tiny](03-01-tiny.md)** or **[Base](03-02-base.md)** when processing speed, low resource requirements, or preservation of spoken language features are important.
- Choose **[Small](03-03-small.md)** when you need a balance between speed, quality, and spoken language preservation.
- Choose **[Medium](03-04-medium.md)** when you need a compromise between transcription accuracy and a relatively faithful representation of speech.
- Choose **[Large-v2](03-05-large-v2.md)** or **[Large-v3](03-06-large-v3.md)** when readability, transcription quality, and reduced post-editing effort are the primary goals.
- Choose **[Turbo](03-07-turbo.md)** when large volumes of recordings must be processed efficiently, and a small reduction in quality is acceptable.


Regardless of the selected model, it is **strongly recommended to test it on a representative sample of your own data** before processing a larger dataset. Audio quality, recording conditions, speaking style, language, and subject matter can all influence the resulting transcript.

> **Tip:** When possible, use the same model throughout a project. Different model sizes can produce noticeably different transcripts from the same recording, and switching models during a project may affect the consistency and comparability of the results.

