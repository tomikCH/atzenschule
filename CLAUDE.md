# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file browser game (`index.html`) for a 3-year-old child learning numbers and alphabet in German and Ukrainian. No build system, no dependencies, no server required — open the file directly in a browser.

```bash
open index.html   # macOS
```

## Architecture

Everything lives in `index.html` as one self-contained file: HTML screens, inline `<style>`, inline `<script>`.

**Screen system:** Multiple `<div class="screen">` elements, only one has class `active` at a time. `showScreen(id)` switches between them (also tracks play time).

**Screens:** `screen-start` → `screen-mode` → `screen-numbers` | `screen-abc` | `screen-memory` | `screen-vocab` → `screen-quiz`

**Language mode** (independent per game, 4 options stored in `numLang` / `abcLang` / `memLang` / `vocabLang`):
- `'de'` — German only
- `'both'` — German first, then Ukrainian
- `'ua-de'` — Ukrainian first, then German
- `'ua'` — Ukrainian only (lowercase letters throughout, no capitals)

**Key managers (JS objects):**
- `CONFIG` — all magic numbers (rates, delays, milestone threshold, etc.)
- `SpeechManager` — wraps Web Speech API; `.speak(text,lang,cb)`, `.queue(items)`, `.unlock()` (iOS unlock); includes iOS 50ms delay after cancel + 5s nudge timer
- `AudioManager` — Web Audio API tones; `.playTap()`, `.playSuccess()`, `.playMatch()`, `.playWrong()`, `.playMilestone()`, `.toggleMute()`
- `ProgressManager` — localStorage persistence; tracks learned numbers/letters/vocab, stars, stickers, today count, play time

**Speech:** `SpeechManager.queue(items)` chains utterances with `CONFIG.SPEECH_PAUSE_MS` (700ms) gap. Compat shims `speak()` and `speakQueue()` delegate to SpeechManager. Ukrainian (`uk-UA`) not available on Windows by default — detected via `speechSynthesis.onvoiceschanged`, yellow banner shown.

**ABC game specifics:**
- `abcLang === 'ua'` or `'ua-de'` → browses `ALPHA_UA` (Ukrainian lowercase а–я, 33 letters)
- `abcLang === 'de'` or `'both'` → browses `ALPHA_DE` (German letters a–z + ä/ö/ü)
- Each entry has `{ letter, word, wordAlt, phAlt, emoji, sentDE, sentUA }`
- `speakLetter()` speaks primary language letter+word, then `wordAlt` in secondary (bilingual modes only)

**Memory game:** `shuffle()` utility + `MEMORY_POOL` (12 pairs total). Difficulty: easy=4, medium=8, hard=12 pairs. Each card has `labelDE` + `labelUA`; `memCardLabel()` returns label(s) per `memLang`. CSS 3D flip.

**Numbers game:** Counting dots — `initCounting()` renders N tappable `.count-dot` buttons below the nav; `tapCountDot(btn,i)` speaks the i-th ordinal and lights the dot.

**Vocab / Wortschatz:** 10 categories, each word card shows emoji + text. `showVocabWords(catIdx)` adds a "🎯 Quiz starten!" button. Words show ✓ badge if learned.

**Quiz mode:** `startQuiz(catIdx)` → `screen-quiz`. Shows emoji, 4 answer buttons (1 correct + 3 wrong shuffled). `checkQuizAnswer(btn)` reads `data-correct` attribute.

**Progress & rewards:**
- `ProgressManager.markNumber/Letter/Vocab()` returns `true` if newly learned → triggers `AudioManager.playSuccess()` + checkmark
- Every `CONFIG.MILESTONE` (5) stars → `showMilestoneBanner()` + sticker earned
- Start screen shows today's count banner and sticker row

**Parent stats:** 5× rapid taps on кекс cat → `showParentStats()` overlay. Shows time, stars, today count, favorite category, per-section progress.

**Dark mode:** `toggleDark()` sets/removes `data-dark` on `<html>`. All colors via CSS custom properties in `:root` and `[data-dark]`.

## Key constraints

- Ukrainian text is **always lowercase** — no capital Ukrainian letters anywhere in the UI or data arrays.
- The cats are SVG inline art representing "Три Кота": компот (orange tabby), кекс (beige/cream), пудинг (gray with pink bow).
- The file is for **private use only** — no analytics, no external requests.
- Always wrap localStorage in try/catch (iOS private mode throws QuotaExceededError).
