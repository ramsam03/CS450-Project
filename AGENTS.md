# Agent instructions

## Project
A website where a visitor uploads a document and/or types task instructions,
and gets back a step-by-step spreadsheet they can download.
Course: CS 450 group project. Hosted on GitHub Pages.

## Current setup
- `index.html`: home page
- `app.html`: the web app. Accepts typed text and .pdf, .txt or .md files,
  and shows the steps in a table
- `comparison.html`: model comparison (task, request and success check
  published; results not added yet)
- `log.html`: public build log
- `judge.html`: judging test page for the model comparison (no tab; linked by address)
- `attribution.html`: AI attribution statement (draft; teammate names to fill in,
  group review not done yet)
- `style.css`: shared blue and white style with tab navigation.
  Every page uses the same tabs; update all of them when adding a page.
- Cloudflare Worker `task-to-steps`: sends app input to the Gemini API.
  It tries `gemini-3.8-flash`, then `gemini-3.5-flash-lite` if the first is
  overloaded. Its code is edited in the Cloudflare dashboard.
- The API key is a Cloudflare secret named `GEMINI_API_KEY`
- PDF text is read in the browser with PDF.js

## Not built yet
- Spreadsheet download
- Comparison results and conclusion
- Limits note
- Concepts page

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
- Do not build the spreadsheet download until the comparison is judged.

## Time-sensitive
- Comparison page and working app: Friday, December 4, 2026
- Limits note and build log: Friday, December 11, 2026
