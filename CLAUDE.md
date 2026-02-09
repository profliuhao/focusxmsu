# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Educational single-page web application explaining how Large Language Models work, built for FOCUS at Montclair State University (Prof. Hao's Lab, School of Computing).

## Tech Stack

- Single self-contained HTML file (`how-ai-works.html`) with inline CSS and JavaScript
- No build system, package manager, or external dependencies (except Google Fonts)
- Pure vanilla HTML5/CSS3/ES6+ — no frameworks or libraries

## Development

Open `how-ai-works.html` directly in a browser. No build step or dev server required.

## Architecture

The app is a scroll-driven educational experience with 5 sections, all in one file:

1. **Hero** — Animated title/subtitle
2. **The Pipeline (Section 01)** — 5-step visualization of LLM processing (tokenization → embedding → attention → prediction → generation)
3. **Interactive Demo (Section 02)** — Simulates tokenization and token-by-token generation with `runDemo()`. Uses hardcoded `demoResponses` object for different input prompts.
4. **Why AI Gets Things Wrong (Section 03)** — Grid of 6 explanation cards (hallucination, bias, sycophancy, etc.)
5. **Temperature Control (Section 04)** — Interactive slider with `softmax()` probability visualization comparing factual vs. creative contexts
6. **Model Comparison (Section 05)** — Side-by-side correct vs. incorrect response cards

**Key JS functions:** `runDemo()` (demo simulation), `softmax(logits, temp)` (probability math), `renderBars()` (probability visualization), `updateTemp()` (temperature slider).

**Scroll animations** use `IntersectionObserver` to add `.visible` class for fade-in effects.

**Theming** uses CSS custom properties on `:root` (dark mode palette with `--accent: #00e5a0`, `--accent2: #00b8ff`). Fonts: Outfit (UI), JetBrains Mono (code/technical).
