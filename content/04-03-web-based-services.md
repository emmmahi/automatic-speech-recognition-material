---
title: "Running Whisper through web-based services"
parent: "4. Using Whisper in different environments"
nav_order: 3
---

# Running Whisper through web-based services (e.g. Hugging Face)

Not all users want to install software or work with command-line tools. Fortunately, Whisper is also available through web-based services, like Hugging Face. Web-based services are often the easiest and quickest way to get started with Whisper because no software installation or programming is required. In many cases, users can begin transcribing audio after uploading a file and selecting a few settings.

## What is Hugging Face?

Hugging Face is a platform that hosts open-source artificial intelligence models and applications. Among these are numerous implementations of Whisper that can be used directly through a web browser. Depending on the application, users may be able to upload files, select different Whisper model sizes, generate transcriptions, create translations, and download the results.

One advantage of Hugging Face is that it offers many different Whisper applications, called [Spaces](https://huggingface.co/spaces). A Space is a web application that provides access to a machine learning model through a graphical interface. Different Spaces may offer different features. For example, some applications support timestamps, while others focus on simple transcription. Hugging Face is particularly useful for users who want to experiment with Whisper before installing any software or gaining experience with command-line tools.

## Before you begin

Make sure that:

- Your audio file is available on your computer.
- The file is in a supported audio format.
- Processing the data through an external service complies with the relevant data protection requirements.
- The data does not contain sensitive information that should not be uploaded to third-party services.

> **Note:** For recordings that contain personal or confidential information, use a secure environment such as [Sensitive Data Desktop](04-05-whisper-on-sensitive-data-desktop.md) instead.

## Accessing Whisper through Hugging Face

1. Open the [Hugging Face website](https://huggingface.co/).
2. Select **Spaces** from the main navigation menu.

   **[ADD SCREENSHOT: Spaces in the Hugging Face navigation menu]**

3. Search for "Whisper" in the **Filter by name** search bar.
4. Browse the available Whisper applications. You can also search for a particular model, e.g. by typing "Whisper large-v2".
5. Choose an application that is marked as **Running** and allows you to upload audio files.

Examples of working Whisper Spaces for audio files:

- [Whisper Web](https://huggingface.co/spaces/Xenova/whisper-web)
- [Whisper Timestamped](https://huggingface.co/spaces/Xenova/whisper-word-level-timestamps)

## How to use Whisper in Hugging Face

### Example: Using Whisper Web

1. Open [Whisper Web](https://huggingface.co/spaces/Xenova/whisper-web) and load the desired audio file. You can paste a link, choose a file from your computer, or record audio directly.
2. Once you have uploaded the audio, you can change the settings. Open them from the **Settings** icon in the lower right corner. The following window opens:

   **[ADD SCREENSHOT: Whisper Web settings window]**

3. Choose the settings:
   - Depending on the current version of the Space, a selection of Whisper model sizes may be available. If you check the **Quantized** box, additional model sizes become available.
   - **Quantized models** are compressed versions of the original Whisper models that require less memory and generally run faster in a web browser. Their transcription accuracy is usually very similar to that of the standard models, although a slight reduction in accuracy may occur in some cases.
   - If you check the **Multilingual** box, you can also select the source language and the task to perform:
     - **Transcribe:** set the source language to the language used in the audio file.
     - **Translate (to English):** set the source language to the language used in the audio file (not English). English is the only target language available.
4. Close the settings window and click **Transcribe audio**.
5. When the output has finished loading, copy it straight from the page, or download it either as a `.txt` file or as a JSON file, which stores the transcription and related metadata in a structured format.

### Example: Using Whisper Timestamped

1. Open [Whisper Timestamped](https://huggingface.co/spaces/Xenova/whisper-word-level-timestamps) and load the desired audio file. You can select a file from your computer or try an example audio file.
2. Once the audio is selected, press **Load model**.
3. Once the model has loaded, set the language of the transcription in the lower right corner.

   **[ADD SCREENSHOT: Language selection in Whisper Timestamped]**

4. Press **Run model**. Whisper Timestamped does not have any additional setting options.
5. When the model has finished running, the transcript appears underneath the audio file. You can copy the text from there or download the transcript as a JSON file, which is the only download format.

> **Note:** Despite the name "Whisper Timestamped", only the downloaded JSON file includes timestamps. The text shown under the audio file does not.

## Things to keep in mind

**Features vary between Spaces:**

- Different Spaces provide different functionality.
- Some Spaces support only certain model sizes.
- Some offer translation in addition to transcription.
- Some include timestamps.
- Output formats vary between Spaces.
- Some settings may only become available after uploading an audio file.

**Speed and availability:**

- Most Spaces process one audio file at a time.
- Processing a large quantity of files through web-based platforms like Hugging Face might be slow compared to high-performance computing options.
- Processing times vary depending on the selected model, audio length, and current system load.
- Larger models generally require more processing time than smaller models.
- Hugging Face is continuously updated, and individual Spaces may change or become unavailable over time.

Web-based services provide an accessible way to explore Whisper without installing software. However, because these services may have limitations in terms of processing speed, available settings, and file handling, users with larger transcription workloads may benefit from [running Whisper locally](04-01-running-whisper-locally.md) or on dedicated computing infrastructure such as [LUMI](05-whisper-workflow-on-lumi.md).
