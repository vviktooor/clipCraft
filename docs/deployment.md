<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/deployment.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# Deployment: clipCraft

Author: WR · [Back to README](../README.md)

## Requirements and dependencies

- Python 3.10 or newer with Tkinter.
- Python packages from `requirements.txt` (`customtkinter`, `moviepy` 1.0.3, `openai`, `assemblyai`, `requests`, `pillow`).
- ImageMagick (`magick` or `convert`) for subtitles; FFmpeg is pulled in by `moviepy` (`imageio-ffmpeg`).
- Network access: OpenAI API (images, `dall-e-3`), AssemblyAI (transcription for subtitles), a public TikTok TTS endpoint (narration).
- API keys: `OPENAI_API_KEY` for images, `ASSEMBLYAI_API_KEY` for subtitles. Using both APIs costs money on your accounts.

## Install, configure, verify and roll back

```bash
git clone https://github.com/vviktooor/clipCraft.git
cd clipCraft
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in the keys, then load them into the shell
export OPENAI_API_KEY=... ASSEMBLYAI_API_KEY=...
python3 -m clipcraft
```

Optional variables: `IMAGEMAGICK_BINARY` (path to `magick` when it is not on `PATH`), `SUBTITLE_FONT` (default `Poppins-Bold`), `APP_LANG` (`en` or `pl`).

Verify: the window opens; with a two-sentence script and only **Voice and video** ticked (no keys needed) the output folder gets `voices/` and `complete_clip.mp4`.
Roll back: check out the previous tag or commit and reinstall `requirements.txt`. Generated clips stay in their output folders.

## Service health and diagnostics

- *Missing settings: OPENAI_API_KEY*: a ticked step needs a key that is not in the environment.
- Subtitles fail with an ImageMagick error: set `IMAGEMAGICK_BINARY` to the full path of `magick`; on Linux allow text rendering in ImageMagick's `policy.xml`.
- Narration fails: the public TikTok TTS endpoint is a third-party service and may be down or rate-limited; retry later.
- Progress and errors are shown in the window and logged by the `clipcraft` logger; keys are never logged.

---

This document is updated with each release.
