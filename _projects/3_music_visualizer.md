---
layout: page
title: Music Visualizer
description: Drop in a song, or follow Spotify or YouTube, and the whole screen shifts colour with the music.
img: assets/img/projects/music-visualizer.png
og_image: https://panreta.github.io/assets/img/projects/music-visualizer.png
importance: 3
live: https://panreta.github.io/music-visualization/
github: https://github.com/Panreta/music-visualization
---

{% include live_demo.liquid %}

## What it is

A browser-based music visualizer. Load an MP3 and the screen slowly shifts colour with the sound, with a soft bar graph you can toggle. Click or drag anywhere to send ripples across the screen.

## Highlights

- **Play mode** plays your own songs; **Listen mode** follows audio from another tab (Spotify, YouTube) or the microphone, without recording anything
- **Five scenes**, including stained glass, that you can switch between
- **A persistent library** stored in the browser, with song lengths, play counts and auto-advance
- **Nothing is uploaded:** all audio stays on your device

## How it's built

Plain HTML, CSS and JavaScript with the Web Audio API and Canvas, and no dependencies or build step.
