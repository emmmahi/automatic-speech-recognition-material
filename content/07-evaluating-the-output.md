---
title: "Evaluating the output"
nav_order: 8
---

# Evaluating the output

## Why evaluate a ready transcript?

After generating a transcript, it is important to evaluate the output before using it for analysis, publication, accessibility purposes, or other downstream tasks. Although Whisper can produce highly accurate transcriptions, no automatic speech recognition (ASR) system is completely error-free. The quality of a transcript can be influenced by many factors, including recording language and quality, background noise, microphone characteristics, speaker accents, overlapping speech, specialized terminology, and the Whisper model used for transcription.

Transcription quality should not be viewed solely as a question of accuracy. Different users may have different requirements for their transcripts. A journalist preparing interview notes may prioritize readability, whereas a researcher studying spoken interaction may want a transcript that preserves hesitations, repetitions, pauses, and other features of spontaneous speech. Similarly, a transcript used for accessibility purposes may have different requirements than a transcript used for linguistic analysis.

It is also important to understand that different Whisper models may produce noticeably different outputs from the same recording. Smaller models often make more recognition errors, meaning that words are transcribed incorrectly. Larger models generally reduce these errors but may simultaneously remove repetitions, filler words, hesitations, and other features of spoken language. As a result, a transcript that appears highly accurate may not necessarily be the most faithful representation of the original recording. (See [Choosing a Whisper model](03-00-choosing-a-whisper-model.md).)

> **The goal is not simply to identify mistakes, but to determine whether the transcript is suitable for its intended purpose.** A transcript that performs well for producing meeting notes or video captions may not be appropriate for detailed linguistic research, and vice versa.

## Accuracy metrics: WER and CER

When a correct reference transcript is available, transcription quality can also be evaluated using quantitative accuracy metrics. Two of the most commonly used metrics in automatic speech recognition are **Word Error Rate (WER)** and **Character Error Rate (CER)**.

WER measures the proportion of words that differ from a reference transcript due to substitutions, deletions, or insertions. CER applies the same principle at the character level. For both metrics, a lower value indicates better performance, and a score of 0% represents a perfect match with the reference transcript.

When comparing different Whisper models, WER and CER provide a useful summary of overall transcription accuracy. However, these metrics require a reference transcript and are therefore often used in research settings and controlled evaluations. In many practical situations, reference transcripts may exist for only a small subset of recordings or may not exist at all.

> **Note:** The course scripts ([chapter 5](05-whisper-workflow-on-lumi.md)) report WER and CER when comparing models. This is possible because the course dataset, FLEURS, comes with a reference transcript for every recording.

Even when WER and CER are available, they show how many errors there are, but not which kind. A missing hesitation, an incorrectly transcribed name, and completely wrong content may contribute equally to the final WER or CER score, despite having very different consequences for the intended use of the transcript. For this reason, quantitative accuracy measures should be combined with additional evaluation that takes into account the typical errors of the model at hand, the intended purpose of the transcript, and which errors matter for that purpose.

## Recognition and representation errors

Before examining specific error types, it is useful to understand the two broad categories of errors that commonly occur in automatic transcripts:

| Category | What happens | Error types in this course |
|---|---|---|
| [Recognition errors](#recognition-errors) | The transcript does not correctly represent what was said. | [Lexical](#lexical-errors), [phonological](#phonological-errors), [morphological](#morphological-errors), [pragmatic](#pragmatic-errors) |
| [Representation errors](#representation-errors) | The transcript changes how the speech is represented, for example by omitting repetitions or filler words. | [Omission](#omission-errors), [addition](#addition-errors), [orthographic](#orthographic-errors) |

Understanding these errors can help users identify potential problems and select appropriate Whisper models and transcription settings for their particular use case.

## What should you check when reviewing a transcript?

When reviewing a Whisper transcript, consider the following questions:

- Are any words or phrases transcribed incorrectly?
- Has any information been omitted?
- Has any information been added that was not present in the recording?
- Are names, numbers, dates, and technical terms represented correctly?
- Are possible loanwords and phrases in another language transcribed correctly?
- Does the transcript preserve the degree of detail required for the intended use?
- Are timestamps correct, if the transcript will be used for captions or subtitles?

The following sections introduce the most common types of transcription errors and explain how to identify them during transcript review.

## Recognition error or representation error?

When evaluating a Whisper transcript, it is useful to distinguish between recognition errors and representation errors. Although both can affect the quality of a transcript, they occur for different reasons.

**Recognition errors** occur when Whisper incorrectly identifies what was said in the recording. In these cases, the transcript does not accurately represent the spoken content.

**Representation errors** occur when Whisper correctly recognizes the speech but represents it differently in the transcript. For example, repetitions, hesitations, or filler words may be omitted, spoken language may be transformed into a more written-like form, or commas and full stops might be in the wrong places.

This distinction is important because a transcript can contain very few recognition errors while still differing substantially from the original recording due to representation errors. Understanding both types of errors can help determine whether a transcript is suitable for its intended purpose.

## Recognition errors

Recognition errors occur when Whisper incorrectly identifies the speech signal itself. In these cases, the transcript does not accurately reflect what was said in the recording. Recognition errors are generally associated with difficulties in speech recognition, such as unclear audio, overlapping speech, background noise, accented speech, or limitations of the transcription model.

Recognition errors are particularly important because they can change the meaning of the transcript. Even a single incorrectly recognized word may alter the interpretation of an utterance.

When reviewing a transcript, recognition errors are often easiest to identify by listening to suspicious sections of the recording while reading the transcript. Unexpected words, unusual phrasing, or sentences that do not make sense in context may indicate a recognition error.

In this course, recognition errors are divided into four categories:

- [Lexical errors](#lexical-errors)
- [Phonological errors](#phonological-errors)
- [Morphological errors](#morphological-errors)
- [Pragmatic errors](#pragmatic-errors)

### Lexical errors

Lexical errors occur when Whisper selects the wrong word. For example:

> **Audio:** We use **based** models.<br>
> **Transcript:** We use **these** models.

Although the transcript remains grammatically correct, the meaning changes because a different word has been selected. Lexical errors are among the most common recognition errors and can substantially affect the content of a transcript. They are particularly important when working with technical terminology, names, or specialized vocabulary.

When reviewing transcripts, pay particular attention to:

- Technical terms
- Place names
- Organization names
- People's names
- Uncommon vocabulary
- Domain-specific terminology

These are often more difficult for ASR systems to recognize correctly than common words.

### Phonological errors

Phonological errors occur when Whisper confuses words that sound similar. For example:

> **Audio:** **Their** results were surprising.<br>
> **Transcript:** **There** results were surprising.

Because similar speech sounds are involved, the model misidentifies the intended word. In some cases these errors may not greatly affect understanding, while in others they can change the meaning of an utterance.

Phonological errors are more likely to occur when:

- Audio quality is poor.
- Multiple speakers overlap.
- Speakers have strong accents.
- Words are pronounced unclearly or reduced in conversational speech.

### Morphological errors

Morphological errors occur when Whisper recognizes the word itself but produces the wrong grammatical form. For example:

> **Audio:** She **went** to the conference.<br>
> **Transcript:** She **go** to the conference.

Or:

> **Audio:** Several **participants** completed the survey.<br>
> **Transcript:** Several **participant** completed the survey.

In these examples, the intended word is generally recognizable, but the grammatical form differs from the original speech.

Morphological errors are less common than lexical and omission errors, but they can still influence meaning and grammatical interpretation.

### Pragmatic errors

Pragmatic errors occur when the literal words may be plausible, but the meaning or communicative function differs from the original speech. For example, a statement may be transcribed as a question, or a question may be transcribed as a statement:

> **Audio:** You completed the survey**.**<br>
> **Transcript:** You completed the survey**?**

Although the words are identical, the communicative meaning changes.

Pragmatic errors are relatively uncommon, but they can affect the interpretation of interviews, conversations, and other interactional speech.

## Representation errors

Representation errors differ from recognition errors because Whisper may correctly recognize the speech but represent it differently in the transcript.

These errors are particularly important because the resulting transcript may appear accurate and readable even though it differs from what was actually said.

Representation errors are often associated with how spoken language is transformed into written language. Modern ASR systems frequently prioritize producing coherent, readable text rather than preserving every characteristic of spontaneous speech.

In this course, representation errors are divided into three categories:

- [Omission errors](#omission-errors)
- [Addition errors](#addition-errors)
- [Orthographic errors](#orthographic-errors)

### Omission errors

Omission errors occur when words or phrases that were present in the recording are missing from the transcript. For example:

> **Audio:** For example, in **in** the market or **like uh** among friends or **or** in some party.<br>
> **Transcript:** For example, in the market or among friends or in some party.

The omitted elements are primarily repetitions and hesitation markers. The main message remains understandable, but some characteristics of the original speech have been removed.

Omission errors occur across all Whisper model sizes, but they are especially common in larger ones. In larger models, omissions often concern:

- Repetitions
- Hesitations
- Filler words
- False starts
- Other features characteristic of spontaneous speech

When evaluating transcripts, ask:

- Have filler words disappeared?
- Have repetitions been removed?
- Does the transcript preserve the level of detail required for the intended purpose?

For some uses, omissions are beneficial because they improve readability. For others, such as linguistic research, they may represent a significant loss of information.

### Addition errors

Addition errors occur when Whisper inserts words that were not present in the original speech. For example:

> **Audio:** We will start tomorrow.<br>
> **Transcript:** We will **definitely** start tomorrow.

The word "definitely" was added despite not appearing in the recording.

Addition errors can be particularly problematic because they introduce information that was never spoken. These additions may resemble what research refers to as **hallucinations**, where the transcript contains unsupported content generated by the model rather than derived from the recording. In extreme cases, these additions may be as long as full sentences.

When reviewing transcripts, unusual words, unexpected phrases, or information that cannot be heard in the original recording should be examined carefully.

### Orthographic errors

Orthographic errors involve differences in writing conventions rather than speech recognition itself. These include:

- Capitalization
- Punctuation
- Formatting
- Representation of proper nouns

For example:

> **Audio:** **We** only use **Whisper,**<br>
> **Transcript:** **we** only use **whisper.**

The spoken content remains unchanged, but the written representation differs. Orthographic errors typically have less impact on meaning than other error types. However, they may still be important when producing captions, publications, accessibility materials, or other public-facing content.

## What errors should you prioritize?

Not all errors have the same impact. When reviewing a transcript:

1. **First**, check for recognition errors, especially lexical errors, as these are most likely to change meaning.
2. **Next**, review omission errors if preserving spoken language features is important.
3. **Then**, check addition errors carefully, as they may introduce information that was never spoken.
4. **Finally**, correct orthographic errors if the transcript will be shared, published, or used as captions.

The importance of each error type depends on the intended use of the transcript. A transcript intended for meeting notes may benefit from the removal of hesitations and repetitions, whereas a transcript used for linguistic research may require these features to be preserved.

> **Key point:** Evaluating a transcript involves more than counting errors. Different types of errors affect transcripts in different ways, and understanding these differences helps determine whether a transcript is suitable for its intended purpose.