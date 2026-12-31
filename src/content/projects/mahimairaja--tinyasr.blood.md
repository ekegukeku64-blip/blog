---
title: "mahimairaja/tinyasr.blood"
owner: "mahimairaja"
name: "tinyasr.blood"
fullName: "mahimairaja/tinyasr.blood"
description: "TinyASR's model in Blood and Metal - 190x Faster than realtime ( GPU Version )"
sourceUrl: "https://github.com/mahimairaja/tinyasr.blood"
stars: 137
forks: 7
language: "Python"
topics: ["apple-silicon", "asr", "blood", "gpu", "macos", "metal", "offline", "on-device"]
license: "Apache-2.0"
homepage: "https://huggingface.co/mahimairaja/tinyasr.blood"
defaultBranch: "main"
snapshotDate: "2026-12-31"
pushedAt: "2026-12-31T04:04:50Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

Speech to text on your Mac's GPU. 10 minutes of audio in about 3 seconds.


  
  
  
  
  


Give it a recording, or just talk to it. It runs TinyASR's speech model on the Mac GPU, so there is no API key and no per-minute bill.


| 10 minutes of speech, M4 MacBook, model loading included | tinyasr.blood | TinyASR, 4 threads |
|---|---|---|
| Cut at silences (use this one) | **about 3 s** | 3.9 s |
| Cut every 20 seconds, a few words can go missing | **about 1.5 s** | 2.3 s |

## Try it

You need an Apple Silicon Mac on macOS 15 or later.

```sh
hf download mahimairaja/tinyasr.blood tinyasr-blood en-es-it-pt.tzf.gz silero_vad.onnx --local-dir tinyasr.blood && cd tinyasr.blood
chmod +x tinyasr-blood && xattr -c tinyasr-blood && gunzip -k en-es-it-pt.tzf.gz
```

**A recording** (the first line converts it to the 16 kHz mono WAV the tool needs):

```sh
ffmpeg -i your-audio.m4a -ar 16000 -ac 1 -c:a pcm_s16le your-audio.wav
./tinyasr-blood transcribe en-es-it-pt.tzf your-audio.wav --vad silero_vad.onnx
```

**Your microphone.** Finished sentences print as you talk, and Ctrl-C stops it:

```sh
./tinyasr-blood live en-es-it-pt.tzf --vad silero_vad.onnx --mic
```

`xattr -c` is there because the tool is not notarized by Apple yet.

## Options

| Command | What it does |
|---|---|
| `transcribe MODEL FILE.wav --vad silero_vad.onnx` | Cuts at silences |
| `transcribe MODEL FILE.wav` | Cuts every 20 seconds: faster, but words at a cut can go missing |
| `live MODEL --vad silero_vad.onnx --mic` | Listens to the built-in microphone |
| `live MODEL --vad silero_vad.onnx FILE.wav` | Runs a recording through live mode |

Without `--mic` or a file, `live` reads raw 16 kHz audio from stdin. Add `--time` to `transcribe` to see where the time goes.

## Does it match TinyASR?

Almost. We ran the same 10 minute recording (608 s) through both:

| Mode | tinyasr.blood | TinyASR | Difference |
|---|---|---|---|
| Cut at silences | 1,797 words | 1,797 words | 2 commas |
| Live | 1,790 words | 1,790 words | 3 punctuation marks |
| Cut every 20 seconds | 1,749 words | 1,749 words | 4 words |

The test is one 608 second English recording, on an M4 MacBook with 16 GB. To run the 20 second test yourself: `scripts/bench.sh MODEL.tzf FILE.wav`.

## Good to know

- Only English is tested. The model also knows Spanish, Italian and Portuguese.
- For clips of a few seconds, TinyASR itself is faster, because starting the GPU takes about 0.2 s.
- Intel Macs, Linux and Windows are not supported.

## Why it is fast

Most of TinyASR's time goes into the encoder, the part that turns sound into something the rest of the model can read. TinyASR runs it on the CPU. We rebuilt it for the Mac GPU, in Blood with Metal kernels written by hand.

## Build from source

You need Blood 0.0.26 and the Xcode command line tools.

```sh
git clone https://github.com/mahimairaja/tinyasr.blood && cd tinyasr.blood
blood build --release -o tinyasr-blood
```

If you change `kernels.metal`, run `scripts/embed_kernels.sh` before you build.

## Credits

- **Speech model and original engine:** TinyASR by dkaraush, Apache-2.0. The model is not retrained or changed, and our code is a port of its Rust source. It was trained mainly on [YODAS v3](https://huggingface.co/datasets/espnet/yodas3), CC BY 3.0.
- **Silence detection:** Silero VAD, MIT.
- **Metal bridge:** adapted from whisper.blood, itself from llama.blood, by Hemant, MIT.
- **This engine:** Apache-2.0. All notices are in `NOTICE`.

This is an independent project, not affiliated with the TinyASR authors.
