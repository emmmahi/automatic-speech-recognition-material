---
title: "Running Whisper locally"
parent: "4. Using Whisper in different environments"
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
- Verify that your computer meets the requirements of the selected model size.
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
<summary><strong>Windows (PowerShell)</strong></summary>

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

</details>


<details markdown="1">
<summary><strong>Windows (Command Prompt)</strong></summary>

```cmd
python -m venv .venv
.venv\Scripts\activate.bat 
```

</details>

### 2. Install Whisper

Once the virtual environment has been activated, install Whisper using Python's package manager, pip:

```shlocal venv
pip install openai-whisper
```

### 3. Install FFmpeg

Some operating systems may also require FFmpeg, which Whisper uses to process audio and video files. If FFmpeg is not already installed on your computer, you will need to install it separately.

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

However, this alternative may require additional configuration to make the FFmpeg executable accessible to Whisper. On macOS, run: 

```shlocal
export PATH="$(python -c 'import imageio_ffmpeg, os; print(os.path.dirname(imageio_ffmpeg.get_ffmpeg_exe()))'):$PATH"
```

This adds the directory containing the FFmpeg executable to your terminal's `PATH` for the current session, allowing Whisper to locate it.
</details>

</details>


<details markdown="1">
<summary><strong>Windows</strong></summary>

On Windows, FFmpeg can be installed using a package manager such as Chocolatey or Scoop. 

If you have Chocolatey installed, open Command Prompt or PowerShell and run: 

```cmd
choco install ffmpeg 
```

Alternatively, if you have Scoop installed, run: 


```cmd
scoop install ffmpeg 
```

You only need to use one of these methods. 

</details>

After installation, close and reopen your terminal to ensure that FFmpeg is accessible. Then check the installation by running:

```shlocal
ffmpeg --version
```

If the command displays version information, FFmpeg is accessible from your terminal and you can proceed with the transcription instructions. 

## Transcribing an audio file

### Preparing your audio file

Before running Whisper, you need an audio file containing speech. Whisper supports several common audio formats, including `.mp3`, `.wav`, `.m4a`, `.flac` and `.ogg`.

Suppose you have an audio file called `recording.wav`. To keep things simple, place the file in the folder from which you will run the Whisper command:

```text
transcription-project/
└── recording.wav
```

### Running the transcription

Once Whisper has been installed, a transcription can be generated using a command such as: 

```shlocal
whisper recording.wav --model small --language en
```

In this example:

- `recording.wav` is the audio file to be transcribed
- `--model small` selects the Whisper small model size
- `--language en` specifies that the recording is in English

Additional options include:

- `--model_dir` specifies where downloaded Whisper models are stored (default: `~/.cache/whisper`)
- `--output_dir` specifies where transcription outputs are saved

If these are not specified, Whisper uses the default locations.

The terminal automatically looks for `recording.wav`v in the current folder. If the audio file is stored in another folder, you must tell Whisper where to find it by specifying the file path.  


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

These files are saved in the same directory as the original audio file unless another output location is specified with `--output_dir`. You can view the generated files by opening the folder on your computer using your file manager. 

