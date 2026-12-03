# CV Studio

A single-file, in-browser CV builder. You edit directly on the CV page, pick a template and accent colour, and save the result as a PDF. No server and no account: everything stays in your browser.

**Live page:** https://claude.ai/artifact/UUWpS7jaVUUYwZ4YEinJWr
**Last updated:** 2026-12-03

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

**Save HTML (works everywhere):** press **Save HTML** to download `Kuldeep-Kumar-CV.html`. Open that file in your browser; it opens the print dialog by itself, so choose "Save as PDF". Use this if **Download PDF** does nothing, which happens inside the Claude preview.

**One page or two:** the **Print: 1 page** button in the top bar switches between a compact one-page print and a roomier two-page print. One page is the default. If your content grows past one page it flows onto a second page.

**No date, title or file path on the PDF:** the page sets zero print margins, which makes Chrome and Edge hide their header and footer. If you still see them, open "More settings" in the print dialog and untick "Headers and footers".

**Save as PDF:** press **Download PDF**, then choose "Save as PDF" as the destination, paper size A4, margins default, and tick "Background graphics" so the Modern template keeps its coloured header.

## Repo layout

```
cv-studio/
  index.html   the whole app (HTML, CSS and JavaScript)
  README.md    this file
  AGENTS.md    rules and backlog for AI agents (Claude Code, Copilot)
  .gitignore
```

## Sections and templates

- **Add section:** the dropdown in the top bar adds Projects, Volunteering, Publications, Awards, Courses, References or a custom section. Give it a title, add items with **Add**, and hover the section to move it up or down, send it to the side column or main column, or delete it. Empty items are left out of the PDF.
- **Templates:** Classic, Modern, Minimal and **Belgium**. Belgium uses the flag colours (a black, yellow and red stripe across the top, yellow heading underlines, red bullets) and puts the skills, languages, certifications and education in a narrow left column with experience on the right. It is a style based on the Belgian flag, not an official or Europass format.
- **Pages:** the **Print: 1 page / 2 pages** button controls the print size. Extra sections make the CV longer, so switch to 2 pages if one page gets too tight.

## Tailor to a job description

1. Click **Tailor to job** and paste the job description.
2. **Check match** asks Claude for a score out of 100, the keywords that match, the gaps, and suggested rewording of your headline, summary and up to five bullets. Each suggestion has an **Apply** button, so nothing changes until you choose.
3. The chat box under it lets you ask follow-up questions, for example "Rewrite my summary for this role" or "Which of my jobs is most relevant?".
4. **Show prompt to copy** builds the same request as plain text, for pasting into a Claude chat.

Rules built into every request: Claude may only reword or reorder facts already on your CV, and anything the job asks for that your CV does not show is listed as a gap and never added. Check every suggestion before you apply it.

Where it works: Check match and the chat run on the published page inside Claude, use your own Claude account (the page asks permission the first time), and count towards your Claude usage. A local file or a GitHub Pages copy has no Claude connection, so only **Show prompt to copy** works there.

## Fonts and photo

- **Fonts:** the top bar has two pickers, one for headings and one for body text: Figtree, Inter, Roboto, Lato, Open Sans, Poppins, Merriweather, Playfair Display, Georgia and Arial. "Template default" goes back to the template's own font. Google Fonts load from the internet; offline the page falls back to a similar system font.
- **Photo:** click the dashed **Add photo** circle at the right of the header and pick an image. It is cropped to a centred square, shrunk to 320 px and saved with the CV in your browser. Hover the photo to switch between round and square, or to remove it. The photo and fonts are included in Save HTML and in the PDF.
- The photo is stored inside the Backup text, so that text gets long.

## Update the CV from LinkedIn

The easiest way is the PDF that LinkedIn makes of your profile.

1. On LinkedIn open your own profile, then More, then Save to PDF.
2. In CV Studio click **Import LinkedIn**, then **Choose LinkedIn PDF** and pick that file. It is read inside your browser and is not uploaded anywhere.
3. A progress bar and a running list show what was found and what was added, skipped or not recognised.
4. New jobs, education, certifications, languages, top skills and links are added. Anything already on the CV (matched by company, school or name) is skipped, and nothing you wrote is overwritten.
5. To replace the headline and summary with the LinkedIn ones, tick the box before choosing the PDF.
6. Check the result and move any new job into place with the up and down buttons.

If the result looks wrong, open "Text read from the PDF (for troubleshooting)" under the progress bar. It shows what the page read from each column, which makes the problem easy to find.

**Alternative:** LinkedIn's full data export. Open "Prefer LinkedIn's full data export instead?" in the same panel and choose the `.zip` as it is, or the CSV files (Positions, Skills, Education, Certifications, Languages, Profile). Get it from Settings & Privacy, Data privacy, Get a copy of your data.

Imported text comes from your own profile. Review it before sending the CV.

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
| M2 | Inline editing on the CV, formatting toolbar, Add Entry buttons | Done | |
| M3 | Templates (Classic, Modern, Minimal), accent colours, PDF output | Done | |
| M4 | Editable, extendable links and contact details; AI-era headline and summary | Done | Old saved data is migrated automatically |
| M5 | Replace the `[Add a measurable result]` placeholders with real numbers | To do | Content task, needs your input (Atlas Copco, Amadeus, OPENLANE) |
| M6 | Check the PDF on A4 | In progress | One page verified for all templates in compact mode. Still to check by hand: link clicks in the saved PDF and your browser's header and footer setting |
| M7 | Save and load a backup as a `.json` file instead of copy and paste | To do | |
| M8 | Dutch and French versions of the CV | Idea | You are working on B2 Dutch and A2 French |
| M9 | A plain ATS-friendly template (single column, no colour) | Idea | |
| M10 | Move to a React + TypeScript project with tests, deployed from git | Idea | See the backlog in `AGENTS.md` |
| M11 | Bring back the checks panel (typos, duplicate skills, placeholders) in the inline editor | To do | It existed in M1 and was dropped in M2 |
| M12 | Import from LinkedIn data export (CSV files) | Done | Tested with sample files; try it with your real export |
| M13 | Font pickers (heading and body) and a photo slot in the header | Done | |
| M14 | Tailor to job: match score, gaps, suggested rewording with Apply, chat | Done | Tested with a stand-in for Claude; try it live inside Claude |
| M15 | Add section dropdown (Projects, Volunteering, etc.) and Belgium template | Done | |
| M17 | Import from the LinkedIn PDF (More, Save to PDF) with progress and a troubleshooting view | Done | Tested with a PDF that imitates LinkedIn's two-column layout; try it with your real PDF |
| M16 | Europass-style template, if wanted | Idea | The Belgium template is a flag-colour style, not an official format |

Status values: Done, In progress, To do, Idea. Update the table whenever a milestone changes.

## Handoff for the next session

Use this when starting a fresh chat or project.

- **Where things are:** the app is one file, `index.html`. Published copies: https://claude.ai/artifact/UUWpS7jaVUUYwZ4YEinJWr (original link) and https://claude.ai/artifact/SKaupoHNLDghrMARyWcTyt (same content). Repo: https://github.com/kuldeepKumar94/cv-studio.
- **Read first:** `AGENTS.md` for the rules (never invent facts, keep print on A4 with floats not grid, plain English) and the backlog.
- **State model:** one object `S` saved in localStorage under `cvstudio2-kuldeep`. Fields: `name`, `headline`, `summary`, `ct` (contact and links), `jobs` (title `t`, employer `e`, dates `d`, place `p`, bullets `b`), `sk` (skill groups `g` and `i`), `lang`, `certs`, `edu`, `interests`, `xs` (extra sections), `photo`, `tpl`, `acc`, `fh`, `fb`, `pg`.
- **Not testable outside Claude:** Tailor to job (Check match and chat) needs the Claude connection of the published page. Elsewhere only "Show prompt to copy" works.
- **Open decisions:** whether to rebuild as React and TypeScript (M10), whether to add Europass (M16), and the checks panel (M11).
- **Content to finish yourself:** the three `[Add a measurable result]` placeholders, and a check of every AI-related claim in the headline and summary.
- **Pushing to GitHub:** Claude cannot push to your repo. Copy the files into your local `cv-studio` folder, then run `git add`, `git commit` and `git push`.

## Changelog

- **2026-12-01**: LinkedIn import now takes the LinkedIn PDF (More, Save to PDF) as the main route, with the data export (.zip or CSV) as an alternative.
- **2026-12-01**: LinkedIn import now shows progress and a per-file report, accepts the `.zip` directly, and explains unrecognised files.
- **2026-12-01**: Final version of this session: milestones renumbered, handoff section added.
- **2026-11-30**: Added extra sections (Add section dropdown) and the Belgium template; empty list items no longer print.
- **2026-11-30**: Added Tailor to job (job description check, suggestions you can apply, chat, copyable prompt).
- **2026-11-30**: Added font pickers (heading and body) and a profile photo.
- **2026-11-30**: Added Import LinkedIn (CSV export files; adds new items, skips duplicates).
- **2026-11-30**: Print now defaults to one A4 page (compact mode, switchable to two pages), hides the browser's date and URL header/footer, and the Minimal template uses two columns.
- **2026-11-30**: Added a Save HTML button because printing is blocked inside the Claude preview. LinkedIn and GitHub links now show icons.
- **2026-11-30**: Verified print: 2 A4 pages in Classic, Modern and Minimal; no sideways scroll at phone width; no console errors.
- **2026-11-30**: Headline is now "AI-Augmented Full-Stack Engineer | React, TypeScript & C#/.NET | Azure | Agentic AI"; the summary mentions AI coding assistants and agents. Contact and links are now a list you can add to and delete from. Links in the PDF are clickable.
- **2026-11-30**: Rebuilt as an inline editor with a formatting toolbar, Add Entry buttons, three templates and accent colours.
- **Earlier**: First version with a form editor, live preview and checks panel.

## Data and storage

- The CV is saved in your browser's localStorage under the key `cvstudio2-kuldeep`. Clearing site data removes it, so use **Backup** and keep the text somewhere safe.
- The older version used the key `cvstudio-kuldeep-v1`. That data is not read by this version.
- **Reset** replaces everything with the built-in draft in the code.

## Known limits

- The PDF import reads the two-column layout of LinkedIn's Save to PDF. I could only test it with a PDF that imitates that layout, so a real PDF may need a small parser fix. Jobs at a company with several roles can pick up the wrong company name; check them. Wrapped certification names are joined by a simple rule.
- The PDF reader and the zip reader load from cdnjs the first time the page loads, so an internet connection is needed for imports.
- Reading a LinkedIn `.zip` needs an internet connection the first time the page loads (the zip reader comes from cdnjs). Offline, unzip the download and select the CSV files instead.
- LinkedIn file names such as `Positions (1).csv` are accepted. Files with unexpected column names are skipped with a message that shows the columns it found.
- The page runs in the browser only, so it cannot save a file directly. PDF output goes through the print dialog.
- The page loads the Figtree font from Google Fonts and falls back to the system font when offline.
- Bold, italic and links are stored as simple HTML inside each field.
