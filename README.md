# whisq-playground

**English** | [日本語](README.ja.md)

An unofficial web tool to visually and audibly compare and play **WHiSq (Wicki–Hayden in Squares)**—an 8×8 note layout designed by **hsjoihs**—alongside the standard Launchpad Chromatic layout and other 8×8 grid layouts.

- **Demo**: [https://sakurada.github.io/whisq-playground/](https://sakurada.github.io/whisq-playground/)
- **Original Concept (WHiSq)**: [sozysozbot/WHiSq](https://github.com/sozysozbot/WHiSq) (by hsjoihs)

## Features

- **Side-by-Side Comparison & Single-Grid View**
  - **Compare (2)**: Displays **WHiSq `(+2, +5)`** on the left (Grid A) and **Launchpad Chromatic `(+1, +5)`** on the right (Grid B) by default (both starting at C3 / MIDI 48).
  - **Single (Left) / Single (Right)**: Focuses on a single enlarged grid centered on screen for playing or inspecting one layout at a time (settings for the hidden grid are preserved).
  - Switch between Sequential `(+1, +8)`, Harmonic Table-like `(+7, +4)`, Jankó-like `(+2, +1)`, Scale (In-Key, 4th shift), or any custom `(Δx, Δy)` intervals and starting MIDI note.
- **Synchronized Note Highlighting & Web Audio Synth**
  - Hovering, clicking, or dragging across pads highlights every matching MIDI note across all visible grids in real time and plays them via the Web Audio API (switchable between E.Piano, Sine, and Pad).
- **Chord Voicing & Shape Visualization**
  - With a chord selected, pressing any pad treats it as the root (`R`), sounds the full chord, and displays its geometric shape with interval degree badges (`3`, `m3`, `5`, `7`, etc.).
- **Real-Time Chord Control with US Left-Hand Keyboard**
  - Supports **Hold mode** by default—hold chord keys with your left hand while playing pads with your right hand (also switchable to Toggle mode or Off).
- **Octave Color Coding & Focus**
  - Color-codes pads by octave and lets you hover or click octave chips in the legend to isolate and compare octave clusters.
- **Duplicate Note Visualization & Live Stats**
  - Highlights duplicate pitches within a grid using dashed borders and count badges (`×2`, etc.), alongside live statistics for unique notes, duplicate pads, pitch range, and missing notes within the range.
- **Automatic English / Japanese UI**
  - Automatically displays the English UI for non-Japanese browsers and Japanese for Japanese browsers, with a `JA / EN` toggle in the header (also supports `?lang=en` / `?lang=ja`).

## US Left-Hand Keyboard Shortcuts

The default is **Hold mode** (the chord is active only while the key is held and reverts when released). Multi-key holds are also supported.

| Key | Chord |
| :--- | :--- |
| `D` | Major |
| `F` | Minor |
| `S` | 7 (Dom7) |
| `A` | m7 |
| `E` | Maj7 |
| `R` | sus4 |
| `W` | add9 |
| `X` | dim7 |
| `Z` | aug |
| `Space` | Single note |

## Structure & Local Usage

Built as a single self-contained HTML file (`index.html`) with no external dependencies or build steps.  
To run locally, simply open `index.html` directly in your browser.

## Credits & Disclaimer

- **WHiSq (Wicki–Hayden in Squares)** is a note layout designed by **hsjoihs**. See the original repository at [https://github.com/sozysozbot/WHiSq](https://github.com/sozysozbot/WHiSq) for details.
- This repository (`whisq-playground`) is an unofficial tool created to compare and explore differences between WHiSq and other 8×8 pad layouts.
