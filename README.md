# ESPM 15 Final Preparation

## Update GitHub Pages
1. Extract the ZIP file. Open the existing repository on GitHub and choose Code > Add file > Upload files.
2. Drag **the contents** of the extracted folder (including `questions/`) onto the upload page. Do not upload the ZIP itself or the enclosing folder. Confirm `index.html`, `modules.json`, `script.js`, `style.css`, `README.md` and all six JSON files under `questions/` appear in the upload list.
3. Commit directly to the existing publishing branch (normally `main`). Keep the existing Pages settings. Once deployment succeeds, open your existing URL; refresh if the old version appears.

## Study modes
- Modules 2–4: traditional randomized practice, 30 questions by default; immediate feedback.
- Module 5: Learning (72 questions; 10 by default, original lecture order, unattempted first), Test (53 questions; 30 by default, delayed feedback by default; optional elapsed timer), Mixed (all 125; 30 by default).
- Cumulative review: all 500 unique questions from Modules 2–5, not the two mode subsets again. Filters allow selection of specific lectures, difficulty, and question type. No Module 1 bank was provided.
- A single paused session is saved per browser. Resume from the homepage. Starting a new session asks before replacing it. Checked answers persist regardless. The elapsed timer pauses when leaving via navigation and is not a countdown.
- Learning retries count as attempts in overall history, but the learning session summary shows the latest answer per question. Test accuracy is kept separately from learning progress; mixed attempts contribute to overall progress. Missed means the most recent checked answer across modes was incorrect. Existing Module 2–3 question IDs and the original history key are retained; older history has no mode breakdown. Storage is local to the browser/origin, not synchronized between devices.
- Matching and multi-select use all-or-nothing grading. Text answers use the supplied accepted variants with case, Unicode and whitespace normalization.

## Add a future module
Upload a new JSON bank under `questions/` using the same schema and unique IDs; add an entry to `modules.json` with `id`, `title`, `file`, and optionally `theme` (forest, teal, olive, pine). For a module with dedicated modes, also add `modes: {"learning": "questions/moduleX-learning.json", "test": "questions/moduleX-test.json"}` pointing to non-overlapping subsets of the full bank. Keep identical records and IDs across subsets and full bank. The homepage and settings adapt automatically. All full banks contribute to cumulative review once per ID. Validate new answer keys and data before publishing.

All questions and keys are public on GitHub Pages. Share only material you have permission to distribute. The separate offline preview is not required for GitHub.
