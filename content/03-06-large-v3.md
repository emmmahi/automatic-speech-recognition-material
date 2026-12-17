---
title: "Large-v3"
parent: "3. Choosing a Whisper model"
nav_order: 6
---

# Large-v3

Large-v3 is the most advanced model in the Whisper family and generally produces the lowest overall error rates. It is designed for users who prioritize transcription quality and readability and have sufficient computational resources available.  

Compared with smaller models, Large-v3 produces fewer lexical and phonological errors and is less likely to introduce additional words that were never spoken. The resulting transcripts are often clear, readable, and suitable for publication with relatively little post-editing.  

However, Large-v3 does not simply reduce errors. It also changes how speech is represented. Repetitions, hesitations, filler expressions, and other interactional details are frequently omitted. Omission errors become one of the most prominent error types, and the resulting transcript may resemble written language more than spoken language. As a result, the most readable transcript is not necessarily the most verbatim transcript. 

## Large-v3 is a good choice when:

- You are creating captions for published content.
- You are producing accessibility materials.
- You are generating meeting minutes or documentation.
- The transcripts will be shared with a wide audience.
- You are using transcripts for summarization, information extraction, or other downstream AI tasks.
- Readability and overall transcription quality are more important than preserving every detail of speech.
