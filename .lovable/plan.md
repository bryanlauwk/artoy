# Trim the codebase by about half, with nothing visible changing

The site (headline, live demo, sample characters, examples, How it works, footer) stays exactly the same. Only code and pictures nothing uses get removed.

## What gets removed

1. **Unused building blocks**: 36 of the 46 pre-made interface pieces that came with the template (sidebar, charts, calendar, carousel, menus, tables, forms and others). Nothing on the site uses them. That's about 3,800 lines.
2. **The retired "Fragment Quest" game**: the game screen and its 5 engine files, plus its test. No page shows it anymore. That's about 2,700 lines.
3. **The unused "Transformation" section**: 81 lines.
4. **Unused styles**: style rules in the main stylesheet that belong only to the removed pieces. It has 4,488 lines now, and a large share is expected to be dead.
5. **Unused pictures**: the old avatars, experience tiles, waitlist art and game scenes the site no longer shows. Each one is checked before it goes.
6. **Unused add-on packages** that only the removed pieces needed, such as charts, calendar, carousel, command menu and drawer.

## What stays

- Everything you can see on the page, the live AI generation, the sample characters and the examples.
- The signup list in the database and its form logic. The demo doesn't show the email form right now, but that code is kept so it can be wired back in.
- The generation test.

## How we confirm nothing broke

- The app builds cleanly after each group of deletions.
- The generation test passes.
- A browser check at desktop and mobile size shows the page, opens the demo, picks a sample character, shows its collection and opens the examples.
- Before/after screenshots of the page match.

## Technical details

- Unused code is found with an import-graph check across `src/`. Each UI file is grepped for its import path before it's deleted.
- Files to delete: `src/components/ui/*`, except files still imported (button, dialog, input, label, separator, sheet, skeleton, sonner, toggle, tooltip, and any the check flags), `src/components/artoy/FragmentQuest.tsx`, `src/components/artoy/quest/`, `src/components/artoy/Transformation.tsx`, `tests/fragment-quest.test.mjs`.
- Only unused pictures go. The first scan reported false positives (for example `lunarie.png`), so each picture is confirmed against the built output and every import before it's removed.
- In `styles.css`, only class selectors with no match in `src/**/*.tsx` are removed (quest-*, transformation-*, and others).
- Packages go with `bun remove`, and only after `rg` shows no import.
- The never-edit Lovable Cloud integration files and `routeTree.gen.ts` are left untouched.
- `scripts/check-legacy-pixelsim.mjs` and its allowlist are updated if they reference deleted files.
