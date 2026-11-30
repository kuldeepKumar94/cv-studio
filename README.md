# CV Studio

A single-file, in-browser CV builder. You edit directly on the CV page, pick a template and accent colour, and save the result as a PDF. No server and no account: everything stays in your browser.

**Live page:** https://claude.ai/artifact/SKaupoHNLDghrMARyWcTyt
**Last updated:** 2026-11-30

## How to run

The whole app is one file, `index.html`. There is nothing to install or build.

**Option 1: open the file**
1. Download or clone this repo.
2. Double-click `index.html`. It opens in your default browser.

**Option 2: local web server** (use this if printing or storage misbehaves from a `file://` page)
```bash
cd cv-studio
python3 -m http.server 8080
# then open http://localhost:8080
```

**Option 3: GitHub Pages**
1. Push `index.html` to your repo.
2. In the repo, go to Settings, Pages, and pick the `main` branch and the `/ (root)` folder.
3. Your CV is then served at `https://<your-username>.github.io/<repo-name>/`.

**Option 4: the hosted copy**
Open the live page linked above. Your edits are saved in that browser only.

**Save as PDF:** press **Download PDF**, then choose "Save as PDF" as the destination, paper size A4, margins default, and tick "Background graphics" so the Modern template keeps its coloured header.

## Repo layout

```
cv-studio/
  index.html   the whole app (HTML, CSS and JavaScript)
  README.md    this file
  AGENTS.md    rules and backlog for AI agents (Claude Code, Copilot)
  .gitignore
```

## Flow

```mermaid
flowchart LR
  A[Open page] --> B{Saved data in browser?}
  B -- yes --> C[Load saved CV]
  B -- no --> D[Load default draft]
  C --> E[Edit on the page]
  D --> E
  E --> F[Select text: bold, italic, underline, sub/superscript, link]
  E --> G[Add Entry / Add bullet / Add link / Add skill group]
  F --> H[Autosave to localStorage]
  G --> H
  H --> I[Choose template and accent colour]
  I --> J[Download PDF: browser print dialog, Save as PDF]
  H --> K[Backup: copy or paste JSON]
```

## How to use it

1. Click any text on the CV and type. Empty fields show grey placeholders.
2. Select text to get the formatting toolbar (bold, italic, underline, subscript, superscript, link).
3. Use **Add Entry** to add a job, **Add** under a job for another bullet, and **Add** under the header for more links or contact details. Hover an item to see its delete button; hover a job to move or delete it.
4. Pick **Classic**, **Modern** or **Minimal**, and an accent colour, from the top bar.
5. Press **Download PDF** and choose "Save as PDF" in the print dialog. If printing is blocked, open the page in its own browser tab.
6. LinkedIn and GitHub links show their logo. Plain-text links in the header (emails, `github.com/...`, `linkedin.com/...`) are made clickable in the PDF automatically.

## Milestones

| # | Milestone | Status | Notes |
|---|-----------|--------|-------|
| M1 | Form-based CV Studio (editor on the left, preview on the right, checks panel) | Done | Original version |
| M2 | Inline editing on the CV, formatting toolbar, Add Entry buttons | Done | Redesigned 2026-11-30 |
| M3 | Templates (Classic, Modern, Minimal), accent colours, PDF output | Done | Print layout not yet checked on a real A4 PDF |
| M4 | Editable, extendable links and contact details; AI-era headline and summary | Done | 2026-11-30. Old saved data is migrated automatically |
| M5 | Replace the `[Add a measurable result]` placeholders with real numbers | To do | Content task, needs your input (Atlas Copco, Amadeus, OPENLANE) |
| M6 | Check the PDF on A4 (page breaks, link clicks, all three templates) | In progress | Page count verified: 2 pages in all three templates. Link clicks in the PDF still to check by hand |
| M7 | Save and load a backup as a `.json` file instead of copy and paste | To do | |
| M8 | Dutch and French versions of the CV | Idea | You are working on B2 Dutch and A2 French |
| M9 | A plain ATS-friendly template (single column, no colour) | Idea | |
| M10 | Move to a React + TypeScript project with tests, deployed from git | Idea | See the backlog in `AGENTS.md` |
| M11 | Bring back the checks panel (typos, duplicate skills, placeholders) in the inline editor | To do | It existed in M1 and was dropped in M2 |

Status values: Done, In progress, To do, Idea. Update the table whenever a milestone changes.

## Changelog

- **2026-11-30**: Verified print: 2 A4 pages in Classic, Modern and Minimal; no sideways scroll at phone width; no console errors.
- **2026-11-30**: Headline is now "AI-Augmented Full-Stack Engineer | React, TypeScript & C#/.NET | Azure | Agentic AI"; the summary mentions AI coding assistants and agents. Contact and links are now a list you can add to and delete from. Links in the PDF are clickable.
- **2026-11-30**: Rebuilt as an inline editor with a formatting toolbar, Add Entry buttons, three templates and accent colours.
- **Earlier**: First version with a form editor, live preview and checks panel.

## Data and storage

- The CV is saved in your browser's localStorage under the key `cvstudio2-kuldeep`. Clearing site data removes it, so use **Backup** and keep the text somewhere safe.
- The older version used the key `cvstudio-kuldeep-v1`. That data is not read by this version.
- **Reset** replaces everything with the built-in draft in the code.

## Known limits

- The page runs in the browser only, so it cannot save a file directly. PDF output goes through the print dialog.
- The page loads the Figtree font from Google Fonts and falls back to the system font when offline.
- Bold, italic and links are stored as simple HTML inside each field.
