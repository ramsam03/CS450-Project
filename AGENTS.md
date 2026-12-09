# Agent instructions

## Project
A website where a visitor uploads a document and/or types task instructions,
and gets back a step-by-step spreadsheet they can download.
Course: CS 450 group project. Hosted on GitHub Pages.

## Current setup
- `index.html`: home page
- `app.html`: the web app. Accepts typed text and .pdf, .txt or .md files,
  shows the steps in a table, and offers two downloads: .CSV Download
  (task-steps.csv, the code from comparison run-04, unchanged) and
  .XLSX Download (task-steps.xlsx, a formatted Excel file built in the
  browser with ExcelJS)
- `comparison.html`: model comparison (task, request, checks, results and
  conclusion published)
- `concepts.html`: the five required class concepts and two chosen ones
  (C2.6 tested failure edge, C3.10 attribution), each linked to evidence
- `log.html`: public build log
- `limits.html`: "Where it breaks" note, built from Owen's 11 tests, with
  what we changed and the retest results
- `judge.html`: judging test page for the model comparison (no tab; linked by address)
- `attribution.html`: AI attribution statement (group review not done yet)
- `style.css`: shared blue and white style with tab navigation.
  Every page uses the same tabs; update all of them when adding a page.
- Cloudflare Worker `task-to-steps`: sends app input to the Gemini API.
  It tries `gemini-3.8-flash` (30-second limit), then `gemini-3.5-flash-lite`
  (40-second limit) if the first is busy, slow or unreachable. Gemini answers
  with a status: a plan, a decline (illegal or harmful requests) or
  clarifying questions, and the app shows each one. Its code is edited in the
  Cloudflare dashboard.
- The API key is a Cloudflare secret named `GEMINI_API_KEY`
- PDF text is read in the browser with PDF.js

## After every work session
Update the public build log (log.html) with one entry containing:
- Date
- What was asked
- Tool and model used
- What came back
- Who did what (agent and each person)
- What the group checked, how, and whether it passed or failed

## Rules
- Record only what actually happened. Never invent contributions or checks.
- Name the specific person for each contribution. Write "the group" only when
  everyone took part.
- Mark anything untested as "not checked".
- Keep failed checks in the log.
- Never include API keys, private conversations, or personal data.
- Use free tools and services only.
- Keep the app's privacy notice accurate when data handling changes.
- Do not change the comparison request or success check after runs begin.
- Do not change the run-04 download code without re-testing it against the six checks.

## Time-sensitive
- Comparison page and working app: Friday, December 4, 2026
- Limits note and build log: Friday, December 11, 2026
