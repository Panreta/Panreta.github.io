---
layout: page
title: Panda Emoji
description: A panda-style 手帐 (bullet journal) that turns daily notes, moods and habits into a growing bamboo garden.
img: assets/img/projects/pandaemoji.png
og_image: https://panreta.github.io/assets/img/projects/pandaemoji.png
importance: 5
live: https://panreta.github.io/PandaEmoji/
github: https://github.com/Panreta/PandaEmoji
---

{% include live_demo.liquid %}

## Inside the app

{% include figure.liquid loading="lazy" path="assets/img/projects/pandaemoji.png" class="img-fluid rounded z-depth-1" alt="Panda Emoji journal: today's bullets on the left, the bamboo garden, weekly mood strip and practice stats on the right" caption="A day in the journal: write bullets on the left, and watch the bamboo garden, weekly moods and practice stats update on the right." %}

## What it is

A cozy personal journal, a 手帐, with a panda theme. You write short bullets about your day, tag how each moment felt, and the app turns them into gentle visual summaries. Create a free account to try it; every journal is private to its owner.

## Highlights

- **Bamboo garden:** every day you write this month, bamboo sprouts on a random patch of the garden, and more bullets grow taller stalks
- **Practice calendar:** the last 16 weeks, coloured by how each day felt on average
- **Weather & you:** how your days felt under each kind of weather
- **Focus areas:** what you've been working on, split by feeling, plus a gallery of the moments you enjoyed with their photos and videos
- **Toolkits for the hard days:** long-term goals, ways to relax, a punchline collection (tap a setup to reveal the joke) and an _emergency kit_ of notes, memories and media to lift you up
- **Background music:** a built-in soothing tune, or upload your own
- **Light and dark themes**

## How it's built

A single-page HTML, CSS and JavaScript app on GitHub Pages, with [Supabase](https://supabase.com) for sign-in, storage and the database. Every table uses row-level security, so each user can only read and write their own entries.
