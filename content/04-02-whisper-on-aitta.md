---
title: "Whisper on AI Inference platform Aitta"
parent: "4. Using Whisper in different environments"
nav_order: 2
---

# Whisper on Aitta – AI inference platform

> **Requirements:** You need an active LUMI project.

Aitta is the LUMI AI Factory's inference service, designed for testing and developing applications and workflows that require AI inference. It allows you to interact with large open-weight models running on LUMI's hardware without managing software installations, GPU resources, or batch jobs.

For speech recognition, Aitta currently provides access to OpenAI's Whisper [Large-v3](03-06-large-v3.md) model. Because the model is hosted by Aitta, users can take advantage of LUMI's computational resources without needing direct access to GPUs or a local Whisper installation. If you require a different Whisper model size, a fine-tuned model, or more control over the transcription workflow, you can run the model yourself on LUMI ([chapter 5](05-whisper-workflow-on-lumi.md)).

![trancription-models-view.png](./assets/trancription-models-view.png)


There are two ways to use Whisper through Aitta:

- **[Web interface](#web-interface)** for quick testing
- **[OpenAI-compatible API](#aitta-api)** for developing applications and automated workflows

For more information, see the [Aitta documentation](https://docs.lumi-supercomputer.eu/laif/inference/aitta/) and the [Aitta website](https://aitta.csc.fi). There is also a [GitHub repository for using large language models (LLMs) through Aitta](https://lumi-ai-factory.github.io/llm-inference-using-aitta/README.html).


## Web interface

![aitta-model-states-view.png](./assets/aitta-model-states-view.png)

The easiest way to try speech recognition with Aitta is through the web interface. After logging in and selecting your LUMI project number, navigate to the Whisper model. The model's status is shown as `Offline`, `Loading` or `Online`, shown in the image above. If the model is `Offline`, select the model and click `Start model`: Aitta allocates the necessary computing resources and loads the model, and the status changes to `Loading`. Starting the model may take several minutes. When the status is `Online`, add your audio with one of the two symbols: the **upload symbol** (an arrow pointing up) uploads an audio file, and the **microphone symbol** records audio directly in the browser (**Record** → **Stop**). Then select **Submit**. The transcript appears in the **Output** box below.


![aitta-whisper-chat-view.png](./assets/aitta-whisper-chat-view.png)


Neither the uploaded audio nor the generated transcript is stored, making the web interface suitable for testing the model and exploring its capabilities. For processing larger numbers of files, or for workflows where you need to save the results, use the Aitta API instead.



## Aitta API

To use the API, you need an access token from the Aitta web page.

**Generating an access token**
1. Go to aitta-auth.csc.fi/myToken, or click the Generate token link on the Aitta homepage. 
2. Log in with your Haka, MyAccessId/Puhuri or CSC account. 
3. Select one of your LUMI projects. Your access token will be tied to this project. If you have only one LUMI project, you may not see the corresponding screen. 
4. The next page displays your access token. You can copy it by clicking on the small clipboard icon. 

> **Important:** Treat the token like a password and keep it secret. Do not share it or commit it to a Git repository.


![Generate token link in the Aitta navigation bar](./assets/aitta-generate-token.png)

The Aitta API is OpenAI-compatible. This means it accepts requests in the same format as OpenAI's own API, so you can use the standard `openai` Python library. The library is only used as a client. Because `base_url` points to Aitta, **your audio is sent to Aitta and processed on LUMI, not sent to OpenAI**.

In the example below:

- `api_key` is your Aitta access token.
- `base_url` directs the requests to Aitta instead of OpenAI.
- `model` selects Whisper Large-v3. 
- `recording.wav` is the audio file to be transcribed, and `result.text` contains the finished transcript.

```python
import openai

client = openai.OpenAI(
    api_key="<your token>",
    base_url="https://aitta-api.csc.fi/openai/v1",
)

with open("recording.wav", "rb") as audio:
    result = client.audio.transcriptions.create(
        model="openai/whisper-large-v3",
        file=audio,
    )

print(result.text)
```
For supported audio formats and further parameters, refer to the [OpenAI Transcriptions Request Specification](https://developers.openai.com/api/reference/resources/audio/subresources/transcriptions/methods/create). Audio files are limited to 25 MiB.

Each recording is one API call. The rate limit for transcriptions is **200 requests per minute** per user or per access token.

## Using Aitta from your own computer or the Jupyter app on LUMI

Because the model runs on Aitta's infrastructure, your own code does not require a GPU and can run anywhere, even on your own computer. The [ADD:Aitta folder of the course repository](ADD-LINK) has two examples:

| Example | Runs on | What it does |
|---|---|---|
| `transcribe_locally.py` | Your own computer | Transcribes your own recordings into text files |
| `aitta_whisper_fleur.ipynb` | Jupyter on LUMI | Transcribes FLEURS test sentences, compares them with the correct transcripts, and calculates the [WER](07-evaluating-the-output.md) |

To run the script on your own computer, create a Python virtual environment and add your access token to a `.env` file. The notebook reads the FLEURS data prepared on LUMI, so run `prepare_data.sh` first ([section 5.0](05-whisper-workflow-on-lumi.md)). Step-by-step instructions for both are in the [README of the Aitta folder](ADD-LINK).