# Content update: Backend (Dec 2026 resume)

## What I did

- Updated the Scout entry in `data/resume.json` to match the owner's new resume PDF. The owner approved every change, and the text was copied exactly:
  - `endDate` changed from `null` to `"2026-12"`, and `dateLabel` from `"Sep 2025 - Present"` to `"Sep 2025 - Dec 2026"`.
  - Highlight 1: "React/Tailwind" became "Next.js/Tailwind".
  - Highlight 3: the in-progress Purely Puff'd Up bullet was replaced with the new "Developed responsive product, wholesale, and contact pages..." bullet.
  - Highlight 2 and `links` are unchanged.
- Replaced `public/resume.pdf` with the owner's new PDF (a byte-identical copy). The owner approved publishing the phone number it contains.
- Projects are unchanged. Fakebook Crawler and Hexagonal Reversi stay on the site, per the owner, even though the new PDF no longer lists them.
- Checked the code for any assumption that Scout is the current role. None needs a change:
  - `sortByDate` (`src/lib/resume.ts`) puts a null `endDate` first, then sorts by newest `endDate`. Scout (2026-12) still sorts ahead of Babel Street (2026-06), so the order is unchanged.
  - `Experience.tsx` opens the first sorted card (`open={i === 0}`), not Scout by name, so Scout still opens on load.
  - Nothing in `src/` names Scout or shows "Present" except the generic formatter and its self-check.

## Decisions

- None. This was content only, approved by the owner, and the schema is unchanged.

## Files changed

- `data/resume.json`
- `public/resume.pdf`
- `docs/phase-notes/content-update-backend.md` (this file)

## Checks

- `npm run check:data`, `lint`, `typecheck`, `format:check`, `build`: all pass.
- `next build` reports a known security vulnerability in Next.js 16.4.1 (a warning; the build still succeeds). No upgrade was done.

## Open questions

- `docs/decisions.md` ("Experience" and "Experience dropdowns") calls Scout the "current role" and says "'Present' counting as newest". The behavior is still right, but the wording is out of date. The coordinator owns that file.
- Should the Next.js security upgrade be scheduled as a separate task?

## Skills used

- None applied (no skill fits a plain content edit).
