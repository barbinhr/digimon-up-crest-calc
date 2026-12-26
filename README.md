# Digimon UP — GR Crest Roll Calculator

A lightweight, single-file web app to undo leveling on a fused GR Crest's third stat and grade the original roll.

## Live Tool
Open the calculator here: https://barbinhr.github.io/digimon-up-crest-calc/

## Features
- **All 11 Crests & Valid Stats:** Select any crest and pick strictly from its possible third stats (`UP` or `RESIST`).
- **Instant Roll Grading:** Undoes leveling automatically to show your original roll, closest tier match, `% of max`, and grade (`S+` through `D`).
- **Reference Roll Table & Formula Modal:** Tap **Details** / **Roll Table** or the **`i`** icon anytime to review tiers and math.
- **Saved History Comparison:** Save calculated rolls locally to compare them side by side, and delete individual entries with `✕`.
- **Expand / Collapse View:** When 4 or more crests are saved, tap **Expand** in the Saved History header to show the full list without scrolling—handy for taking screenshots.
- **Export to `.txt`:** Tap **Export .txt** in the Saved History header to download a formatted text summary of your saved crest rolls.

## Formula
`Displayed third stat ÷ (Crest level + 1) = Original roll`

## Notes
- All calculations and `.txt` exports run locally in your browser.
- Saved comparison history is stored in your device's `localStorage` and is never uploaded anywhere.
- If you're contributing edits, stick to `index.html`.
