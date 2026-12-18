---
layout: page
title: Sudoku Sprinkles
description: A cute, colourful Sudoku where every puzzle is solved by a robot before you get it.
img: assets/img/projects/sudoku.png
og_image: https://panreta.github.io/assets/img/projects/sudoku.png
importance: 4
live: https://panreta.github.io/Sudoku/
github: https://github.com/Panreta/Sudoku
---

{% include live_demo.liquid ratio="4 / 5" %}

## What it is

A playful Sudoku game with three levels, combo scoring, confetti and synthesized music.

## Highlights

- **Guaranteed-unique puzzles:** a random full grid is built, then cells are removed in symmetric pairs only while exactly one solution remains. A backtracking solver then replays it from scratch, and the 🤖 chip shows how many guesses it needed.
- **Helpers:** notes, auto-notes, "where can this number go?", peek, hints and undo
- **Scoring:** speed bonuses, streaks, and COMBO / SUPER COMBO multipliers, with your best score saved per level
- **Sound with no audio files:** music and effects are synthesized with Web Audio
- **Keyboard support:** `1`–`9`, `N` for notes, `Z` for undo, `H` for a hint, arrow keys to move

## How it's built

Plain HTML, CSS and JavaScript with no build step, plus unit tests for the generator, the solver and the scoring.
