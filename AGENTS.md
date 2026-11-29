# Portfolio

Adrian Rozo's personal portfolio and the case-study site for the XUs apps.
Live at **https://www.adrianrozo.com**, hosted on Vercel (project `portfolio`),
deployed from GitHub `henryadrianrozo/portfolio` on push to `main`.

Static site, no build step: `index.html` plus `styles.css`, `lightbox.js` and
`spotify.js`. One product-brief folder per project (`xusall/`, `xusmemories/`,
`xuscurrency/`, `xuscalendar/`, `xuspomodoro/`, `xusnotes/`, `xusdemocracy/`).
They all share one template: header and screenshots on the left (sticky on
desktop), and the brief on the right that scrolls: the problem, who it is for,
three key decisions, four highlights, and my role. The homepage calls the link
"product brief", and the project name links to it too. Copy comes from each
app's own product docs, and claims no research that was not done. The styles
live under "case study template" in `styles.css`.

`xusmemories/XUsMemories_Handoff/` is the app's original design spec, kept
locally and gitignored. It is not site content.

`.env.local` holds the Spotify credentials and is untracked. Do not commit it.

<!-- STATUS:BEGIN -->
**Updated:** 2026-10-05 · `6b1bf2b`  
**State:** Live at adrianrozo.com. Every project, including XUsAll, now has a product brief (problem, who it is for, key decisions, highlights, my role) instead of an overview and six highlights.  
**Last shipped:** Homepage link renamed "product brief", the project name links to its brief, a new XUsAll brief covering the brand, principles and design system, and a sticky screenshot column on desktop. The MySpace "time travel" idea was tried as a mockup and dropped.  
**Missing:** Case studies for XUsContacts and XUsPhotos, which stay off the site until they ship.  
**Next:** Adrian to read the briefs for voice and correct anything that overstates. Add XUsContacts to the homepage and give it a brief once it is approved on the App Store.
<!-- STATUS:END -->


## Status block

At the end of a session, and in the same commit as any feature-sized piece of
work, update the `STATUS:BEGIN`/`STATUS:END` block at the top of
`AGENTS.md`: the date, the current commit hash, and the
State / Blocked / Next lines. Keep it to those few lines; the detail belongs in
the prose below it.

`~/Developer/PROJECT_STATUS.md` is generated from that block, so it is the only
place this project's status needs to be written. Nothing is copied anywhere
else by hand.

## Agent tools

This file is the single set of instructions for any coding agent (Codex reads
`AGENTS.md`; Claude Code reads `CLAUDE.md`, which contains only `@AGENTS.md`
and so imports this file). Write instructions here, never in `CLAUDE.md`.
