<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/user-guide.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# User guide: clipCraft

Author: WR · [Back to README](../README.md)

## Roles and access

One local user. API keys are taken from environment variables only and never typed into the window.

## Step-by-step scenarios

1. Paste the story into **Script**.
2. Choose the **Output folder**, **Image size** (`1024x1792` portrait, `1024x1024`, `1792x1024`), **Chapter length (characters)** and **Narrator voice**.
3. Tick the **Steps**: **Generate images**, **Voice and video**, **Subtitles**.
4. Click **Create clip**. The status line shows the step and progress (for example *Working: images (2/5)*).
5. When it says *Done*, open the output folder: `images/image_N.png`, `voices/chapterN.mp3`, `complete_clip.mp4` and `complete_clip_subtitles_<time>.mp4`.

The script is split on whole sentences up to the chapter length; each chapter becomes one image and one voice clip.

## Errors and FAQ

- *Paste a script first.*: the script field is empty.
- *Chapter length must be a whole number above 0.*: fix the chapter length.
- *Missing settings: …*: set the named environment variable and restart the app.
- *Step … failed: …*: the named step stopped (network, API quota, ImageMagick); files from earlier steps are kept.
- **Can I make a clip without paying for APIs?** Yes: tick only **Voice and video** and put your own `image_1.png`, `image_2.png` … in `images/`.

---

This document is updated with each release.
