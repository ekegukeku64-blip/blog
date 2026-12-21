---
title: "zhu-j-faceonlive/Chotu-TTS"
owner: "zhu-j-faceonlive"
name: "Chotu-TTS"
fullName: "zhu-j-faceonlive/Chotu-TTS"
description: "One-megabyte streaming text-to-speech (TTS). Runs ~100x real time on a single CPU core, offline, in Python or in the browser via ONNX + WebAssembly. Built for LLM voice agents and edge devices."
sourceUrl: "https://github.com/zhu-j-faceonlive/Chotu-TTS"
stars: 102
forks: 1
language: "JavaScript"
topics: ["browser-tts", "edge-ai", "javascript", "llm", "offline", "on-device-ai", "onnx", "onnxruntime"]
license: "Apache-2.0"
homepage: "https://huggingface.co/spaces/Zhu-FaceOnLive/Chotu-TTS"
defaultBranch: "main"
snapshotDate: "2026-12-21"
pushedAt: "2026-12-20T07:37:36Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# Chotu-TTS

### One-megabyte text-to-speech that streams. On a CPU, in a browser, offline.

[*图片：Live demo*](https://huggingface.co/spaces/Zhu-FaceOnLive/Chotu-TTS)
[*图片：Model*](https://huggingface.co/Zhu-FaceOnLive/Chotu-TTS-v0.3)

*图片：Model size*
*图片：Speed*
*图片：First audio*
*图片：Runtime*
*图片：Python*
*图片：License*

[**Live demo**](https://huggingface.co/spaces/Zhu-FaceOnLive/Chotu-TTS) · **Quick start** · **Integration guides** · **Voices** · **How it works** · **FAQ**


---

**Chotu-TTS** is a tiny neural text-to-speech (TTS) model for English. The whole model, vocoder included, is a single **0.99 MB ONNX file**. It needs no GPU, runs about **100x faster than real time on one CPU core**, and it is *streaming*: it starts speaking a few milliseconds after the first words arrive, which makes it a natural fit for **LLM voice agents**, **on-device assistants**, **embedded and edge devices**, and **offline speech in the browser**.


  


The live playground runs the model entirely on your device. Nothing is uploaded.

## Why Chotu-TTS

| | |
| --- | --- |
| **Tiny** | 0.99 MB quantized. Smaller than a single photo, small enough to bundle in a web page, a mobile app or firmware. |
| **Fast** | About 100x real time on one laptop core. A 7-second sentence is generated in about 70 ms. |
| **Streaming both ways** | Feed text word by word, get audio chunk by chunk. Speech starts before the sentence is finished. |
| **Runs anywhere** | Plain ONNX (opset 17): Python, C++, Rust, Swift, Kotlin, Go, and WebAssembly in the browser. |
| **8 blendable voices** | US and UK English, male and female. Mix any of them to create new voices. |
| **Private by design** | Fully offline. Text and audio never leave the device. |
| **Open** | Apache-2.0. Commercial use allowed. |

## Quick start

```bash
git clone https://github.com/zhu-j-faceonlive/Chotu-TTS.git
cd Chotu-TTS
pip install -r requirements.txt
python chotu_tts.py "The voice you are hearing right now fits inside one megabyte." -o hello.wav
```

Or from Python:

```python
from chotu_tts import ChotuTTS

tts = ChotuTTS()
tts.save("Hello from a one megabyte voice.", "hello.wav")

for chunk in tts.stream("Audio arrives while it is still being generated."):
    ...  # float32 mono, 24 kHz: send it to speakers, a socket, an encoder
```

No PyTorch, no GPU, no API key. The model files ship in this repository, so the only thing fetched at first run is a 13 MB English pronunciation model.

## Integration guides

Every snippet in these guides was run against the model before publishing. Pick the path that matches what you are building.

| Guide | You get | Time |
| --- | --- | --- |
| **Python** | Text to WAV, NumPy arrays or audio chunks; voice blending; command line | 1 min |
| **Real-time playback** | Speech through the speakers while it is still being generated | 2 min |
| **LLM voice agent** | Speak an LLM's answer while the LLM is still writing it (OpenAI, Ollama, vLLM, llama.cpp) | 5 min |
| **OpenAI-compatible server** | `POST /v1/audio/speech` endpoint that existing OpenAI SDK code can call | 3 min |
| **Browser** | Offline speech in any web page with two files and WebAssembly | 5 min |
| **Raw ONNX (any language)** | The exact tensor contract for C++, Rust, Swift, Kotlin, Go and others | 10 min |

### Give an LLM a voice

```python
import sounddevice as sd
from openai import OpenAI
from chotu_tts import ChotuTTS, SAMPLE_RATE

client, tts = OpenAI(), ChotuTTS()

def llm_text(prompt):
    stream = client.chat.completions.create(
        model="gpt-4o-mini", stream=True,
        messages=[{"role": "user", "content": prompt}],
    )
    for event in stream:
        if event.choices and event.choices[0].delta.content:
            yield event.choices[0].delta.content

with sd.OutputStream(samplerate=SAMPLE_RATE, channels=1, dtype="float32") as speaker:
    for chunk in tts.stream_text(llm_text("Explain photosynthesis in two sentences.")):
        speaker.write(chunk)
```

### Drop-in OpenAI speech endpoint

```bash
pip install fastapi uvicorn
uvicorn examples.server:app --port 8000

curl http://localhost:8000/v1/audio/speech \
  -H "Content-Type: application/json" \
  -d '{"model":"chotu-tts-v0.3","input":"Hello from one megabyte.","voice":"af_heart"}' \
  -o hello.wav
```

### Speech in a web page

```html

  import { ChotuTTS } from "./chotu-tts.js";

  const tts = new ChotuTTS({ workerUrl: "./chotu-worker.js" });
  await tts.load();
  document.querySelector("button").onclick = () =>
    tts.speak("Hello from your own web page.", { voice: "af_heart" });

```

## Voices

Eight built-in voices, each an 896-byte vector. Each sample is raw, unedited model output.

| Voice | Accent | Gender | UTMOS | Sample |
| --- | --- | --- | ---: | --- |
| `af_heart` | US | Female | 4.46 | [▶ Listen](https://huggingface.co/Zhu-FaceOnLive/Chotu-TTS-v0.3/resolve/main/samples/af_heart.wav) |
| `am_fenrir` | US | Male | 4.46 | [▶ Listen](https://huggingface.co/Zhu-FaceOnLive/Chotu-TTS-v0.3/resolve/main/samples/am_fenrir.wav) |
| `am_adam` | US | Male | 4.45 | [▶ Listen](https://huggingface.co/Zhu-FaceOnLive/Chotu-TTS-v0.3/resolve/main/samples/am_adam.wav) |
| `am_michael` | US | Male | 4.44 | [▶ Listen](https://huggingface.co/Zhu-FaceOnLive/Chotu-TTS-v0.3/resolve/main/samples/am_michael.wav) |
| `af_bella` | US | Female | 4.38 | [▶ Listen](https://huggingface.co/Zhu-FaceOnLive/Chotu-TTS-v0.3/resolve/main/samples/af_bella.wav) |
| `bm_lewis` | UK | Male | 4.33 | [▶ Listen](https://huggingface.co/Zhu-FaceOnLive/Chotu-TTS-v0.3/resolve/main/samples/bm_lewis.wav) |
| `bf_emma` | UK | Female | 4.30 | [▶ Listen](https://huggingface.co/Zhu-FaceOnLive/Chotu-TTS-v0.3/resolve/main/samples/bf_emma.wav) |
| `af_nicole` | US | Female | 4.01 | [▶ Listen](https://huggingface.co/Zhu-FaceOnLive/Chotu-TTS-v0.3/resolve/main/samples/af_nicole.wav) |

UTMOS is an automatic estimate of naturalness on a 1 to 5 scale, as recorded in `model/config.json`. The same samples are in `model/samples/`.

**Blend voices** with one argument:

```python
tts.save("A voice that is not in the list.", "blend.wav", voice={"af_heart": 0.6, "am_adam": 0.4})
```


## How it works


Most TTS systems wait for a complete sentence before making a sound. Chotu-TTS needs only about eight phonemes of look ahead (one or two words), so in a voice assistant it can begin speaking almost as soon as the LLM does.

1. **Text becomes phonemes** on the device.
2. **A few phonemes go in.** One call takes the next handful plus a short look ahead.
3. **Audio comes straight out.** The vocoder is inside the same ONNX file, so each call returns finished 24 kHz audio.
4. **State carries the thread.** Nine small tensors hold what the model remembers between calls, so speech continues without a seam.


## Model files

| File | Size | Speed on one core* | Use it when |
| --- | ---: | ---: | --- |
| `chotu_tts_v0_3_int8_all.onnx` | 0.99 MB | 98x real time | Default. Smallest; best for browsers and embedded targets |
| `chotu_tts_v0_3_int8_mm.onnx` | 1.25 MB | 93x real time | Only MatMul layers quantized; slightly closer to the float model |
| `chotu_tts_v0_3_fp32.onnx` | 3.69 MB | 74x real time | Float reference, or a base for your own quantization |
| `chotu_tts_v0_3.pt` | 4.40 MB | | PyTorch checkpoint the ONNX files were exported from |

\* Measured on an Intel Core i7-12700T, one thread, ONNX Runtime 1.32, on a 6.8-second sentence; the first audio chunk was ready 4 to 5 ms after the first model call. Expect lower figures on phones and in WebAssembly.


Quality and size next to other open TTS models


The chart and the figures for other models come from the original release of this model and were not re-measured here.

| Model | Parameters | Deployable size | Streaming | License |
| --- | ---: | ---: | --- | --- |
| **Chotu-TTS v0.3** | **~0.8M** | **0.99 MB** | **Phoneme-level in, audio out** | **Apache 2.0** |
| KittenTTS-nano (v0.8) | ~15M | ~24 MB | Chunk / sentence | Apache 2.0 |
| Piper VITS (medium) | ~15-30M | ~63 MB per voice | Sentence | GPL-3.0 / MIT + per-voice |
| Kokoro-82M (ONNX) | 82M | ~92 MB | Sentence | Apache 2.0 |
| F5-TTS (v1 Base) | ~335M | ~1.35 GB | Chunked | CC-BY-NC-4.0 |


## Repository layout

```
Chotu-TTS/
├── chotu_tts.py          Single-file Python wrapper and command line tool
├── requirements.txt
├── model/                ONNX models, vocabulary, config, 8 voices, audio samples
├── examples/             quickstart.py · stream_playback.py · server.py (OpenAI-compatible)
├── guides/               Six integration guides
├── web/                  Browser demo: chotu-tts.js client, WebAssembly worker, playground page
└── assets/               Diagrams and screenshots
```

## FAQ


Does it need a GPU or an internet connection?

No. It runs on one CPU core and works fully offline once the files are on the device.


Which languages are supported?

English only, with US and UK pronunciation.


Can I use it commercially?

Yes. The model and the code are Apache-2.0. One caveat: the browser worker bundles espeak-ng (GPL-3.0-or-later) for pronunciation; see the browser guide.


Can it clone a voice?

Not in v0.3. You can create new voices by blending the eight built-in ones.


How does it compare to Kokoro, Piper or KittenTTS?

It is far smaller (about 1 MB against tens of megabytes) and streams at phoneme level instead of sentence level. Larger models are more expressive and handle rare words better. Choose Chotu-TTS when size, latency or running on-device matter most.


Can I run it on a Raspberry Pi, a phone or a microcontroller-class board?

Anything that runs ONNX Runtime can run it; see the raw ONNX guide. It has only been benchmarked on a desktop CPU and in desktop Chromium for this repository.


Is there speed or pitch control?

The model has no such inputs. Time-stretch or resample the output if you need them.


## Limitations

- English only, eight fixed voices, no voice cloning.
- A model this small occasionally mispronounces rare names and is less expressive than models hundreds of times larger.
- Do not use synthetic speech to impersonate people or mislead listeners about who is speaking.

## License and credits

Apache License 2.0. See LICENSE and NOTICE.

Chotu-TTS was created by **KingNish**. This repository packages the unmodified v0.3 weights, voices, samples and diagrams with a Python wrapper, examples, integration guides and a browser demo.

---


**If Chotu-TTS is useful to you, a ⭐ helps other people find it.**

[Live demo](https://huggingface.co/spaces/Zhu-FaceOnLive/Chotu-TTS) · [Model on Hugging Face](https://huggingface.co/Zhu-FaceOnLive/Chotu-TTS-v0.3) · Integration guides
