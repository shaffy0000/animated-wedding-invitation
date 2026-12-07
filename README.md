# Animated Wedding Invitation — Web Page to Video

**A cinematic digital wedding invitation built with HTML, Canvas and GSAP: an embossed velvet envelope with a gold wax seal opens to reveal the card, then the same page is rendered frame-by-frame into a 1080×1920 video for sharing.**

> 🔒 **Source code is private.** This repository is a showcase of the project.

![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-3D%20transforms-1572B6?logo=css3&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-timeline-88CE02?logo=greensock&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-renderer-339933?logo=nodedotjs&logoColor=white)
![Puppeteer](https://img.shields.io/badge/Puppeteer-headless%20Chrome-40B5A4?logo=puppeteer&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-H.264%20export-007808?logo=ffmpeg&logoColor=white)

<p align="center">
  <img src="screenshots/invitation-animation.gif" alt="Invitation animation" width="300" />
</p>

## Overview

Digital invitations are usually shared on WhatsApp and Instagram as short vertical videos. This project builds the invitation as a **single self-contained web page** — so the design is crisp, editable text rather than baked artwork — and adds a small **Node.js renderer** that drives the page in headless Chrome and exports it as a frame-perfect **17.5-second, 1080×1920, 60 fps MP4**.

The animation tells a short story: a maroon velvet envelope covered in embossed florals settles into frame, light glides across the emboss, the gold wax seal glints, the scalloped flaps swing open towards the camera, the ivory deckled-edge card lifts into place, and the text fades in from blur to focus before a gold-foil sweep crosses the couple's names.

## Key features

- **Seven-act GSAP timeline** — envelope arrives → seal glint and press → flaps swing open → card lifts → content reveal (blur → focus) → gold-foil sweep and slow camera "breathe-in" → soft fade for a seamless loop.
- **Procedurally drawn artwork** — the deckled card edge, embossed florals (flowers, buds, leaves, vines), scalloped flaps with perforated borders and the floral relief on the seal are drawn in code, with a **deterministic PRNG** so every render is identical.
- **Paper realism** — embossed paper texture, raised rim band and groove, light catching the cut edges, flaps mirrored so the pattern never visibly repeats, a realistic gold seal image, and gold line-art corner ornaments.
- **Typography** — Pinyon Script for the names, Cormorant Garamond and Cinzel for the details; text is split into characters/words for staggered reveals, with a moving gold-foil highlight on the names.
- **Deterministic gold dust** — particle sparkle rendered as a pure function of time, so it can be scrubbed or seeked exactly.
- **Seekable player API** — the page exposes `window.OPENER` (`seek(t)`, `DURATION`, `ready`), plus keyboard controls (Space = play/pause, R = replay) and a `?debug` scrubber for fine-tuning timing. `?clean` disables autoplay for rendering.
- **Responsive stage** — the 1080×1920 composition scales to fit any browser window, so the same page works as a live web invitation.
- **Video renderer (`tools/render.mjs`)** — Puppeteer opens the page at 1080×1920, waits for fonts and assets, then for every frame calls `OPENER.seek(t)` and captures a PNG (`video` mode, 60 fps), or grabs stills at chosen timestamps (`snap` mode). FFmpeg then encodes the frames to H.264.

## Tech stack

| Area | Tools |
| --- | --- |
| Invitation page | HTML5, CSS (3D transforms, filters, masks), Canvas 2D, GSAP 3, Google Fonts |
| Rendering pipeline | Node.js, Puppeteer (headless Chrome), FFmpeg |
| Output | 1080 × 1920 H.264 MP4 at 60 fps, 17.5 s |

## Screenshots

Frames from the rendered video:

| Sealed envelope | Flaps opening | Text reveal | Final card |
| :---: | :---: | :---: | :---: |
| ![Sealed envelope](screenshots/01-sealed-envelope.jpg) | ![Flaps opening](screenshots/02-flaps-opening.jpg) | ![Text reveal](screenshots/03-text-reveal.jpg) | ![Final invitation card](screenshots/04-invitation-card.jpg) |

## How it works

```
index.html  ──(GSAP timeline, paused)──►  window.OPENER.seek(t)
     ▲                                            │
     │ Puppeteer, 1080×1920, ?clean              ▼
tools/render.mjs ── for each frame t = i / 60 ──► PNG frames ──► FFmpeg ──► wedding-invite.mp4
```

Because every visual element — including the dust particles — is a pure function of the timeline time, seeking to any frame gives exactly the same picture, which makes the export smooth and free of dropped frames regardless of how fast the machine renders.

## Status

✅ Complete — delivered as both a live web page and a rendered MP4. Personal details shown on the card are part of the original invitation artwork and are intentionally left out of this README.
