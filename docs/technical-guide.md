<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/technical-guide.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# Technical guide: clipCraft

Author: WR · [Back to README](../README.md)

## Architecture and dependencies

| Module | Role |
|---|---|
| `clipcraft/chapters.py` | `split_into_chapters()`: whole sentences up to the chapter length |
| `clipcraft/config.py` | `Settings.from_env()`: keys and paths from the environment; `missing()` lists what the selected steps lack |
| `clipcraft/pipeline.py` | Steps: `generate_images` (OpenAI `dall-e-3`), `generate_voices` (TikTok TTS), `generate_video` (moviepy, 30 fps, H.264/AAC), `add_subtitles` (AssemblyAI SRT + ImageMagick captions) |
| `clipcraft/tiktokvoice.py` | TTS client adapted from GiorDior's TikTok-Voice-TTS (credited in the file) |
| `clipcraft/gui.py` | CustomTkinter window; runs the steps in a worker thread |
| `clipcraft/i18n.py`, `locales/` | EN/PL strings; `APP_LANG`, then system locale, then English |

Heavy libraries are imported inside each step, so the GUI and tests start without them.

## API, database, integrations, security

- External APIs: OpenAI Images (`OPENAI_API_KEY`), AssemblyAI transcription (`ASSEMBLYAI_API_KEY`), public TikTok TTS endpoints listed in `tiktokvoice.py` (no key, third-party, no availability guarantee).
- No database; all output is files in the chosen folder.
- Security: keys only from the environment (`.env.example` lists the names), never shown in the UI or written to logs; `.env` is git-ignored. The script text is sent to OpenAI, AssemblyAI and the TTS service.

## Tests, maintenance and diagnostics

```bash
ruff check . && ruff format --check .
python3 -m unittest discover -s tests
python3 .github/wr/repo_check.py .
```

- `tests/test_chapters.py`: sentence splitting and length limits.
- `tests/test_config.py`: settings from the environment and missing-key detection.
- The API steps are not covered by automated tests (they need paid keys); check them by hand with a short script.

---

This document is updated with each release.
