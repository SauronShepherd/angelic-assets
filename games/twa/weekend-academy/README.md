# The Weekend Academy — CCAO-F Mock Exam Hall

This local package contains the English CCAO-F practice game for the `twa` section of Angelic Articles.

- `index.html` is a single-file game: CSS, JavaScript, the rewritten question bank and the 15 exam queues are embedded in the page.
- It contains 15 complete 60-question mock exams: five easy, five medium and five hard. Each paper follows the local seven-domain blueprint and uses a 120-minute in-memory timer.
- The player chooses an entry level, always starts at Mock 1, then advances through Mock 5 before moving to the next level: Easy → Medium → Hard. Starting at Medium skips Easy; starting at Hard is the final five-paper run.
- The playable pool combines the authored scenario bank built from the local CCAO-F folder with the five final mock exams in `book_1.docx`. Questions, options and explanations are rewritten for the boarding-school weekend voice; they are not official Anthropic exam items.
- The raw 694-item folder bank was audited for coverage, but entries with generic rationales or conflicting answer keys were not promoted blindly into scored papers.
- Answers remain editable until submission. Feedback and explanations appear only in the final autopsy, with exact-match scoring for multiple-response questions.
- The game deliberately stores no player state: no `localStorage`, no account, no progress export, no resume flow and no network call. Reloading or leaving ends the current paper.
- The layout is intentionally a normal reading-width page rather than a fullscreen experience, with keyboard-friendly buttons, visible question navigation and responsive mobile cards.

The game is independent preparation, not official examination content or a scaled-score predictor. It is not affiliated with, endorsed or sponsored by Anthropic PBC or Pearson VUE. Claude and Anthropic are trademarks of Anthropic PBC.
