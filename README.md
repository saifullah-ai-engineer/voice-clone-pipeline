# Voice Clone Pipeline

A lightweight, fully local voice cloning and lip-sync pipeline for content creators who want talking-head videos with their own cloned voice, using free open-source models and no paid APIs.

![Demo](assets/demo.png)

*Preflight check on a fresh clone. The pipeline files are in the repo, but a reference voice, the Sopro install, and the MuseTalk checkout are things you add yourself before the first synthesis run. The screenshot shows that starting state honestly, rather than a finished video.*

Current release: v0.1.0.

## About

This project packages a complete workflow for creating talking-head videos with a cloned voice:

1. **Voice cloning:** record 10 to 60 seconds of clean speech, then synthesize any script in that voice.
2. **Lip-sync:** take existing video footage and sync the lips to the newly generated narration.

It is built for creators who want HeyGen-style avatar videos using only free, open-source models that are safe for monetized content (Apache-2.0 and MIT licensed). The voice cloning stage runs locally on CPU with no paid APIs. The lip-sync stage can run locally from a MuseTalk checkout, or through the included Google Colab notebook, which is set up for a free T4 GPU.

## Components

| Stage | Model | Size | License |
|---|---|---|---|
| Voice cloning | Sopro TTS v2-turbo | 120M params | Apache-2.0 |
| Lip-sync | MuseTalk v1.5 | See the MuseTalk repo | MIT |

- **Sopro TTS:** zero-shot voice cloning from 5 to 20 seconds of reference audio, about 2x realtime on CPU.
- **MuseTalk:** audio-driven lip synchronization for existing video footage (single-step latent inpainting, no diffusion loop).

## Demo

There is no hosted demo. The demo runs locally, and it needs three things that are deliberately not in this repo: your own private reference voice recording, the Sopro model install, and a MuseTalk checkout with its model weights. The Colab notebook notes that the MuseTalk weights are about a 4 GB one-time download.

So a fresh clone looks like the screenshot at the top of this page: the script and notebook are present, and the rest is setup. Once setup is done, the demo is the usage flow below: add a reference voice, synthesize a short script, then lip-sync a short clip to the generated audio.

## How it works

```text
reference voice (10 to 60s, private, in voices/)
        |
        v
scripts/synthesize.sh  ->  Sopro TTS  ->  output.wav (narration in your voice)
        |
        v
your talking-head video + output.wav
        |
        v
MuseTalk (local checkout or MuseTalk_Colab.ipynb)  ->  lip-synced video
```

The repo itself is small on purpose. It holds the synthesis wrapper script, the Colab notebook for the lip-sync stage, and an empty `voices/` folder for your private reference audio. The models come from their own projects, so they keep their own licenses and update paths.

The Colab notebook walks through the lip-sync stage in six steps: check the GPU, clone MuseTalk and install its dependencies, download the model weights, upload your video and audio, run inference, then preview and download the result. On a T4 GPU it estimates roughly 1 to 2 minutes per 10 seconds of video.

## Setup

```bash
git clone https://github.com/saifullah-ai-engineer/voice-clone-pipeline.git
cd voice-clone-pipeline
python3 -m venv venv
source venv/bin/activate
pip install sopro
# MuseTalk setup: clone https://github.com/TMElyralab/MuseTalk and follow its README
```

Before your first run, open `scripts/synthesize.sh` and make sure it calls the `soprotts` command from the environment where you installed Sopro. If the script is not executable on your machine, run `chmod +x scripts/synthesize.sh` once.

For lip-sync without a local GPU, open `MuseTalk_Colab.ipynb` in Google Colab, set the runtime type to GPU, and follow the notebook steps.

## Usage

1. Add a reference voice: place a 10 to 60 second clean WAV or MP3 (single speaker, no music, no background noise) in `voices/`.
2. Synthesize narration:

   ```bash
   ./scripts/synthesize.sh --ref voices/my_voice.wav --out output.wav "Your script here"
   ```

3. Lip-sync: run MuseTalk inference with your source video and the generated `output.wav`, either from your local MuseTalk checkout or through `MuseTalk_Colab.ipynb`.

## Tests

This repo has no automated test suite yet. That was verified by listing the repo contents for v0.1.0: `README.md`, `MuseTalk_Colab.ipynb`, `scripts/synthesize.sh`, and `voices/.gitkeep`. The practical check today is the preflight state in the screenshot above, followed by a short synthesis and lip-sync run with your own reference voice.

## Privacy note

Never commit personal voice recordings to a public repo. A voice sample lets anyone clone your voice. The `voices/` directory is git-ignored by default (only `.gitkeep` is tracked). Keep reference audio private.

## License

This pipeline's scripts and docs are MIT licensed. The underlying models keep their own licenses (Sopro: Apache-2.0, MuseTalk: MIT). Both permit commercial and monetized use.
