# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file browser game (`index.html`) for a 3-year-old child learning numbers and alphabet in German and Ukrainian. No build system, no dependencies, no server required — open the file directly in a browser.

```bash
open index.html   # macOS
```

## Architecture

Everything lives in `index.html` as one self-contained file: HTML screens, inline `<style>`, inline `<script>`.

**Screen system:** Multiple `<div class="screen">` elements, only one has class `active` at a time. `showScreen(id)` switches between them.

**Screens:** `screen-start` → `screen-mode` → `screen-numbers` | `screen-abc` | `screen-memory`

**Language mode** (independent per game, stored in `numLang` / `abcLang` / `memLang`):
- `'de'` — German only
- `'ua'` — Ukrainian only (lowercase letters throughout, no capitals)
- `'both'` — both languages, spoken sequentially via `speakQueue()`

**Speech:** Web Speech API. `speakQueue(items)` chains utterances with a 420 ms gap. Ukrainian (`uk-UA`) is not available on Windows by default — the app detects this via `speechSynthesis.onvoiceschanged` and shows a yellow install-instructions banner.

**ABC game specifics:**
- `abcLang = 'de'` or `'both'` → browses `ALPHA_DE` (German letters a–z + ä/ö/ü)
- `abcLang = 'ua'` → browses `ALPHA_UA` (Ukrainian lowercase а–я, 33 letters)
- Each entry has `{ letter, word, wordAlt, emoji }` — `wordAlt` is the translation into the other language, used in `'both'` mode
- `speakLetter()` speaks primary language once, then `wordAlt` once in the secondary language — never repeats

**Memory game:** Fisher-Yates shuffle of 8 pairs from `MEMORY_POOL`. Each card has `labelDE` + `labelUA`; `cardLabel()` returns the right label(s) based on `memLang`. CSS 3D flip via `transform-style: preserve-3d` / `rotateY(180deg)`.

## Key constraints

- Ukrainian text is **always lowercase** — no capital Ukrainian letters anywhere in the UI or data arrays.
- The cats are SVG inline art representing the show "Три Кота": компот (orange tabby), кекс (beige/cream), пудинг (gray with pink bow).
- The file is for **private use only** — no analytics, no external requests.
