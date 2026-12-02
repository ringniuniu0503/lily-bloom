# Lily Bloom — Hand-Gesture Controlled Flower

An interactive web experiment: open your hand and a lily blooms, close your fist and it folds back into a bud. Built as a vibe-coding exploration of gesture-based interaction in the browser.

用手勢控制百合花綻放的互動網頁：張開手 → 花開，握拳 → 花合。

![Lily Bloom](ver3_06.png)

## How it works

- **Hand tracking:** [MediaPipe Hands](https://developers.google.com/mediapipe) detects 21 hand landmarks from the webcam in real time.
- **Openness score:** the average fingertip-to-wrist distance is divided by the average knuckle-to-wrist distance, so the score stays stable whether your hand is near or far from the camera.
- **Smoothing:** the score is eased (10% per frame) to avoid flicker.
- **Animation:** the score maps to one of 13 illustrated frames (`ver3_00`–`ver3_12`), stepped one frame at a time so the bloom feels organic rather than jumping.
- **Feedback:** a status label (bud → opening → blooming → full bloom), a progress bar, and a mirrored hand-skeleton preview help users understand what the system sees.

## Design notes

- Minimal dark UI keeps the focus on the flower.
- The camera only starts after the user clicks **start camera**, and the live preview is shown so it's clear when the camera is on.

## Run it

Open `index.html` in a browser (Chrome recommended) and allow camera access. Camera access requires `https://` or `localhost`, so for local testing you can run:

```bash
npx serve .
```

## Tech

HTML · CSS · JavaScript · MediaPipe Hands (via CDN)

---

Designed & built by Wei Hsin Chen (Ring) · [Portfolio](https://weihsinchendesign.framer.website/)
