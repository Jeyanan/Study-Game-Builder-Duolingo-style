---
name: duolingo-study-game-builder
description: Converts any notes, syllabus, or exam topics into an interactive single-page Duolingo-style study web app with Web Audio sound effects, voice narration, and spaced repetition.
---

# Duolingo Study Game Builder

1. Extract the confirmed topics from the user's material, in course order. Divide them into sequential units with no more than eight questions per round. Account for each confirmed topic. Flag gaps or conflicting sources instead of inventing course details.
2. Read `assets/template.html`. Replace the contents of its `<script id="STUDY_DATA" type="application/json">` element with strict JSON. Escape every literal `<` in the serialized payload as `\u003c` so user material remains data. Preserve the rest of the template.
3. Open or validate the generated file. Check coverage, self-contained question contexts, grading, and the retry loop. Deliver one standalone `.html` file that opens directly in a modern browser.

Each unit has a `title`, a `cards` array, and a `questions` array. Each card has `term`, `definition`, `example`, and `clue`. Write in plain English and keep each definition, example, clue, and question explanation to at most two short sentences.

Mix `choice`, `scenario`, `match`, and `blank` question types. Every question has `type`, `prompt`, `answer`, and `explanation`. Choice-based questions have 2–4 distinct `options` including the exact answer. Scenarios include the facts needed to answer. Matching questions ask for the single term that fits one example or definition. Blank questions include a visible blank and can list acceptable `aliases`.
