# Nilgiri Studios Team Dashboard

A responsive content-management dashboard for the Nilgiri Studios podcast and social channels.

## Sections
- **Calendar:** quarterly schedule, filters, event creation/editing, calendar upload (CSV/JSON).
- **Production & content:** task ownership, production status and publishing tracker.
- **Guest management:** guest pipeline, outreach stage, follow-up dates and profile links.
- **Team & operations:** team roles, responsibilities and weekly workflow.
- **Analytics & growth:** monthly KPI tracking for Meta and YouTube.

## Design
Uses the Nilgiri Studios navy/cyan/blue identity, a layered gradient background, floating SVG vector motifs, scroll-progress indicator, intersection-based reveal animations, responsive layouts and reduced-motion accessibility support.

## Run locally
Open `index.html` in a modern browser. Keep `logo.webp`, `favicon.png`, and `favicon.ico` beside `index.html`.

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload all project files to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.

## Data storage note
This static version stores edits in the current browser using `localStorage`. It does not provide live multi-user sync or sign-in. Use a shared backend (for example Supabase or Firebase) with authentication to collaborate across team devices. Export/import JSON is available for manual backups.

## Quarterly calendar upload
CSV headers: `date,platform,category,format,title,notes,owner,status,deadline,url`
JSON can be an array of event objects or an object containing an `events` array.
