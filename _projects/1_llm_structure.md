---
layout: page
title: Mathematical Visualizations
description: Interactive diagrams that explain LLMs and the math behind them, one clickable block at a time.
img: assets/img/projects/llm-structure.png
og_image: https://panreta.github.io/assets/img/projects/llm-structure.png
importance: 1
live: https://panreta.github.io/LLM-Structure/
github: https://github.com/Panreta/LLM-Structure
---

{% include live_demo.liquid %}

## What it is

A growing library of interactive diagrams for understanding large language models through intuitive math. Each diagram is a picture of an idea; tap any block in it to open the derivation and the story behind it.

## Topics so far

- **LLMs:** one transformer layer and attention, rotary position embedding (RoPE), softmax temperature and hallucination, GRPO, the transformer wavefunction
- **Optimization & information:** from gradient descent to Muon, Bregman divergence and KL, least squares
- **Probability:** Bayes' rule, the normal distribution, high-dimensional geometry, Brownian motion to Black–Scholes
- **Analysis & physics:** Taylor to Fourier series, the Euler–Lagrange equation, the Riemann integral, diagonalization, the finite element method

## How it's built

Plain Jekyll on GitHub Pages with no build step. Each diagram is a data entry plus a folder of Markdown blocks, with MathJax for equations, so adding a new topic only means adding files.
