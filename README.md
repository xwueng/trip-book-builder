# My Trip Book — Class Guides

Facilitation materials for **My Trip Book**, a photo trip-book class that runs entirely inside Claude — no separate app to install.

## What's in this repo

| File / folder | What it's for | Who it's for |
|---|---|---|
| [`Instructor_Guide.html`](./Instructor_Guide.html) | Full facilitator copy — setup, step-by-step scripts, teacher notes, checklists | Instructors / helpers |
| [`Student_Handbook.html`](./Student_Handbook.html) | Same steps, plain language, no notes — the live version students open on their device | Students |
| [`Student_Handbook.pdf`](./Student_Handbook.pdf) | Print-ready copy of the Student Handbook — every section expanded, page numbers on every page. Regenerated from the HTML with every revision so the two always match | Students (printed handouts) |
| [`trip_book_spec.md`](./trip_book_spec.md) | The build spec — tells Claude how to build a trip book. Students point their Project at it by pasting one line into Project instructions (no download needed) | Referenced by student projects (not meant to be read as a guide) |
| [`instructions_spec.md`](./instructions_spec.md) | The build spec for Claude to create/maintain `Instructor_Guide.html` and `Student_Handbook.html` — shared structure, typography, and design rules for the two guides | Used when editing the guides (not meant to be read as a guide) |
| [`San_Francisco_demo_book.html`](./San_Francisco_demo_book.html) | Finished example trip book, flipped through on the projector on day one to show the goal. The cover has a scrapbook collage of every photo; tap it to open the book. Each page has a short note and a box of fun facts that fills the page. Page 2 shows every photo and the map as small pictures, sized to fit — tap one to open its page, swipe up or down on a page to come back. Tap the right or left side (or swipe) to turn pages; pinch with two fingers to zoom | Instructors (demo only) |
| [`San_Francisco_demo_book.pdf`](./San_Francisco_demo_book.pdf) | Static PDF export of the same demo book (screenshot-through-pages, per the "PDF generation" section of `trip_book_spec.md`) — handy for printing or sharing where a live flip-book isn't practical. Keeps the cover collage; leaves out the page of small pictures | Instructors (demo only) |
| [`Demo Photos/`](./Demo%20Photos) | Source photos used to build the San Francisco demo book | Instructors (reference only, not needed by students) |
| [`feedback/feedback_home_page.html`](./feedback/feedback_home_page.html) | **Trip Book Questions & Feedback** page — what a trip book is, Common questions, and the question form built into the page (no sign-in needed) | Students, families, anyone with the link |
| [`feedback/feedback_setup.md`](./feedback/feedback_setup.md) | How the feedback page, Google Form and email script fit together; live form settings; how to add a Common question and answer questions | Owner (maintaining the feedback setup) |
| [`feedback/feedback_form.gs`](./feedback/feedback_form.gs) | Public copy of the Google Apps Script that first created the form and emails each new question to the owner (email address removed) | Owner (reference only — do not rerun) |

## Viewing the guides

The HTML files are hosted live via **GitHub Pages**, so they open directly in a browser with full formatting, the sidebar contents menu, and the "Print / Save as PDF" button all working:

- **Instructor Guide:** `https://<your-username>.github.io/<repo-name>/Instructor_Guide.html`
- **Student Handbook:** `https://<your-username>.github.io/<repo-name>/Student_Handbook.html`
- **San Francisco demo book:** `https://<your-username>.github.io/<repo-name>/San_Francisco_demo_book.html`
- **Questions & Feedback page:** `https://<your-username>.github.io/<repo-name>/feedback/feedback_home_page.html`

(Replace `<your-username>` and `<repo-name>` with your actual GitHub username and this repo's name.)

`trip_book_spec.md` and `instructions_spec.md` don't need Pages — GitHub renders Markdown natively, so viewing them directly in the repo ([trip_book_spec.md](./trip_book_spec.md), [instructions_spec.md](./instructions_spec.md)) is enough. The `Demo Photos` folder is just a reference — GitHub shows the images in-browser if you click into the folder, but there's no need for a Pages link to it. `Student_Handbook.pdf` and `San_Francisco_demo_book.pdf` don't need Pages either — GitHub previews PDFs directly, or click "Download" for a local copy.

## Making edits

1. Edit the file(s) locally or directly on GitHub.
2. Commit and push (or re-upload via the web UI).
3. GitHub Pages rebuilds automatically — changes are usually live within a minute.

Every Student Handbook revision updates **both** `Student_Handbook.html` and `Student_Handbook.pdf` — push them together. The Instructor Guide is HTML only (no PDF).

If you edit the Instructor Guide or Student Handbook, keep both in sync — see `instructions_spec.md` for the shared structure/design rules both docs follow, and the verification checklist to run before publishing an update.

## Questions & Feedback

Students and families ask questions on the Questions & Feedback page. The form inside it is a Google Form in the owner's Google account, and a Google Apps Script emails each new question to the owner. Neither lives in this repo — see [`feedback/feedback_setup.md`](./feedback/feedback_setup.md) for how the pieces connect and the form's live settings.

To add a Common question, edit `feedback/feedback_home_page.html` on GitHub (pencil icon), find the line `To add a question`, and paste a new question block under it. Never post the asker's name or email.

## Setup this repo needs (one-time)

- Repo visibility: **Public** (required for free GitHub Pages).
- **Settings → Pages → Source:** Deploy from a branch → `main` → `/ (root)`.
