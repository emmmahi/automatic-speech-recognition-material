---
title: "Whisper on Sensitive Data Desktop"
parent: "4. Using Whisper in different environments"
nav_order: 4
---

# Whisper on Sensitive Data Desktop

> **Tutorial:** For an exercise-based tutorial on Whisper in SD Desktop, see [CSC's Sensitive Data Services – Exercise: Automated speech recognition with Whisper](https://docs.csc.fi/data/sensitive-data/tutorials/whisper-course/index.html).

In some situations, audio recordings may contain sensitive information that should not be uploaded to public web services or processed in standard computing environments. Examples include research interviews, healthcare recordings, personal information, and other confidential materials. For these situations, CSC provides Sensitive Data Desktop (SD Desktop), a secure virtual desktop environment designed for storing and analyzing sensitive research data.

Unlike the other Whisper environments described in these instructions, SD Desktop is selected primarily because of **data protection requirements** rather than computational performance or ease of use. When recordings cannot be processed using public services or standard computing environments, SD Desktop provides a secure alternative within CSC's protected infrastructure.

SD Desktop allows researchers to use Whisper while keeping sensitive data within CSC's secure environment throughout the transcription workflow.

## What is SD Desktop?

SD Desktop is a secure cloud-based Linux desktop that can be accessed through a web browser. Users can store, access, and analyze sensitive data within the environment without downloading the data to their local computer.

The environment functions similarly to a standard desktop computer but includes additional security measures designed to protect sensitive data. Certain workflows may therefore differ from those used in standard computing environments.

SD Desktop includes a variety of research tools and allows additional software, such as Whisper, to be installed through the SD Software Installer.

## Before you begin

Before using Whisper in SD Desktop, make sure that:

- You have a CSC user account.
- Multi-factor authentication (MFA) is enabled for your CSC account.
- You belong to a CSC project that has both SD Desktop and SD Connect enabled.
- Your audio or video file is available for upload.
- The material may legally be processed within the secure environment.

## Workflow

### 1. Upload data through SD Connect

Before audio files can be processed in SD Desktop, they must first be uploaded to SD Connect.

SD Connect is a secure file-storage service that allows sensitive files to be transferred into CSC's sensitive-data environment. Upload your audio or video file to the appropriate SD Connect project and folder using the SD Connect web interface.

Once the upload has completed, the file will be available for import into SD Desktop.

### 2. Access SD Desktop

Open the SD Desktop service in your web browser and connect to your virtual desktop. After logging in:

1. Select the correct CSC project.
2. Open your virtual desktop.
3. Open the **Data Gateway** application.
4. Import the desired audio file from SD Connect into the desktop environment.

The imported file is now available for transcription within SD Desktop.

### 3. Install Whisper

Whisper can be installed through the **SD Software Installer**. After installation, Whisper becomes available as a command-line tool within SD Desktop. The version provided by CSC is based on Faster-Whisper-XXL.

### 4. Run a simple transcription

Open a terminal inside SD Desktop and navigate to the directory containing your audio file. To transcribe a recording:

```bash
whisper recording.mp3 --model medium --threads 4
```

In this command:

- `recording.mp3` is the audio file to be transcribed.
- `--model medium` selects the [Medium](03-04-medium.md) Whisper model.
- `--threads 4` allows Whisper to use four CPU threads during processing.

Once processing is complete, Whisper automatically generates transcription output files.

## Additional options

### Specifying the language

Specify the language spoken in the recording like this:

```bash
whisper recording.mp3 \
  --model large \
  --language English \
  --threads 4
```

Specifying the language may improve the processing speed and can help prevent incorrect language detection in some recordings.

### Speaker diarization

Some versions of Whisper available in SD Desktop support **diarization**, which attempts to identify and separate different speakers within a recording. For example:

```bash
whisper interview.mp4 \
  --model large \
  --diarize pyannote_v3.0 \
  --num_speakers 2
```

In this example, Whisper attempts to identify two different speakers in the interview.

### Saving the output

You can specify an output directory using the `-o` parameter:

```bash
whisper recording.mp3 \
  --model large \
  --language English \
  -o transcription_results
```

The transcription files will be saved inside the specified directory. Typical output files may include:

| File | Contents |
|---|---|
| `recording.txt` | Plain-text transcription |
| `recording.srt` | Transcription with timestamps, suitable for captions |
| `recording.vtt` | Web-compatible subtitles |
| `recording.json` | Structured transcription data that can be used for further computational analysis |

## Reviewing the transcript

Even when using large models, automatic speech recognition systems will produce the occasional recognition error. After transcription:

- Review the transcription before using it for research purposes.
- Check names, abbreviations, numbers and specialized terminology carefully.
- Compare samples of the transcript against the original recording.
- Verify the output of diarization if speaker identification is important.

See [Evaluating the output](07-evaluating-the-output.md) for more guidance.

## Things to keep in mind

- SD Desktop is designed for secure processing of sensitive data rather than large-scale batch processing.
- The primary reason for choosing SD Desktop is data security, not transcription speed or computational performance.
- Files must be transferred through SD Connect before they can be processed in SD Desktop.
- Whisper in SD Desktop is provided as a command-line tool after installation through the SD Software Installer.
- Larger models generally require more processing time than smaller models.
- Diarization may be useful for interviews involving multiple speakers but should always be manually checked.
- Sensitive data should remain within the secure environment unless appropriate permissions and export procedures have been followed.
- Review generated transcripts before using them for research, reporting, or publication.
