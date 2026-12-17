---
title: "Running Whisper locally"
parent: "Using Whisper in different environments"
nav_order: 1
---

# Running Whisper locally

Whisper can be installed and run directly on a personal computer. In this approach, audio files are processed on the user's own device, and no external service is required once the software has been installed.

Running Whisper locally gives users direct control over the software, model selection, and transcription settings. It also allows audio files to remain on the local machine throughout the transcription process.

The performance of a local installation depends on the available hardware. Smaller Whisper models can typically run on most modern computers, while larger models may require more powerful processors, graphics cards, or memory.

## Prerequisites

Before starting:

- Ensure that Python is installed on your computer.
- Ensure that you have sufficient disk space for Whisper models and transcription outputs.
- Prepare audio or video files in a supported format (e.g. `.wav`, `.mp3`, `.m4a`, `.flac` or `.ogg`).
- Verify that your computer meets the requirements of the [selected model size](03-00-choosing-a-whisper-model.md).
- Have basic familiarity with the command line.

## Installing Whisper

### 1. Create a virtual environment

Before installing Whisper, create and activate a Python virtual environment. This keeps the Whisper installation separate from other Python packages on your computer.

Open a terminal application (Command Prompt or PowerShell on Windows, Terminal on macOS or Linux).

<details markdown="1">
<summary><strong>Linux and macOS</strong></summary>

```shlocal
python3 -m venv .venv
source .venv/bin/activate
```

</details>

<details markdown="1">
<summary><strong>Windows</strong></summary>

```powershell
python -m venv .venv
.venv\Scripts\activate
```

</details>

### 2. Install Whisper

Once the virtual environment has been activated, install Whisper using Python's package manager, pip:

```shlocal
pip install openai-whisper
```

### 3. Install FFmpeg

Whisper uses FFmpeg to process audio and video files. If FFmpeg is not already installed on your computer, you will need to install it separately.

<details markdown="1">
<summary><strong>Linux (Ubuntu / Debian)</strong></summary>

```shlocal
sudo apt update
sudo apt install ffmpeg
```

</details>

<details markdown="1">
<summary><strong>macOS</strong></summary>

Install FFmpeg using [Homebrew](https://brew.sh):

```shlocal
brew install ffmpeg
```

If you cannot use Homebrew, for example because you do not have administrator rights, you can install the `imageio-ffmpeg` Python package instead:

```shlocal
pip install imageio-ffmpeg
```

This alternative requires one more step to make the FFmpeg executable accessible to Whisper:

```shlocal
export PATH="$(python -c 'import imageio_ffmpeg, os; print(os.path.dirname(imageio_ffmpeg.get_ffmpeg_exe()))'):$PATH"
```

This adds the directory containing the FFmpeg executable to your terminal's `PATH` for the current session, allowing Whisper to locate it.

</details>

<details markdown="1">
<summary><strong>Windows</strong></summary>

Install FFmpeg using `winget`, then close and reopen your terminal:

```powershell
winget install Gyan.FFmpeg
```

</details>

After installation, check whether FFmpeg is available:

```shlocal
ffmpeg --version
```

If the command displays version information, FFmpeg is accessible from your terminal and you can proceed.

## Transcribing an audio file

### Preparing your audio file

Before running Whisper, you need an audio file containing speech. Whisper supports several common audio formats, including `.mp3`, `.wav`, `.m4a`, `.flac` and `.ogg`.

Suppose you have an audio file called `recording.wav`. To keep things simple, place the file in the folder from which you will run the Whisper command:

```text
transcription-project/
└── recording.wav
```

### Running the transcription

```shlocal
whisper recording.wav --model small --language en
```

In this example:

- `recording.wav` is the audio file to be transcribed
- `--model small` selects the Whisper [Small](03-03-small.md) model
- `--language en` specifies that the recording is in English

Additional options include:

- `--model_dir` specifies where downloaded Whisper models are stored (default: `~/.cache/whisper`)
- `--output_dir` specifies where transcription outputs are saved

If these are not specified, Whisper uses the default locations.

### Audio files in another folder

The terminal looks for `recording.wav` in the current folder. If the audio file is stored elsewhere, give Whisper the full file path:

<details markdown="1">
<summary><strong>Linux and macOS</strong></summary>

```shlocal
whisper /home/user/recordings/recording.wav --model small --language en
```

</details>

<details markdown="1">
<summary><strong>Windows</strong></summary>

```powershell
whisper C:\Users\user\recordings\recording.wav --model small --language en
```

</details>

### Output files

After the transcription is complete, Whisper generates output files containing the transcription in several formats, such as plain text (`.txt`) and subtitle files (`.srt` and `.vtt`).

By default, these files are saved in the folder where you ran the command, unless you set another location with `--output_dir`. You can view the generated files by opening the folder in your file manager.

