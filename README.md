# Study Game Builder

Turn a study guide, syllabus, or topic list into a single untimed study game. Learners follow a unit path, review concept cards, and practise multiple choice, scenarios, term matching, and fill-in-the-blank questions. The game includes XP, streaks, five hearts, synthesized sound, optional narration, and end-of-round retries. Progress saves locally where browser storage is available.

## Quick start

1. **Set up your assistant.** For a Custom GPT or ChatGPT Project, upload `SKILL.md` and `assets/template.html` and tell the assistant to follow the skill. For Codex, copy the skill files into `~/.codex/skills/study-game-builder/` or a repo's `.agents/skills/study-game-builder/`, then start a new session.
2. **Add your material.** Attach your notes and use the prompt below. The assistant returns a self-contained HTML file.
3. **Open the game.** Open the returned HTML file in a current browser. To try the included demo, open `assets/template.html` directly. Narration uses your browser's installed voices.

**Prompt:** `Use $study-game-builder to turn these study notes into one interactive HTML study game.`

This is an independent project inspired by Duolingo's study mechanics.

## MIT License

Copyright (c) 2026 Study Game Builder contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
