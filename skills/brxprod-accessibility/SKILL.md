---
name: brxprod-accessibility
description: Audit a page's accessibility on a Bricks site running the Bricks Productivity plugin (BRXProd), and fix what the audit finds. Use when asked to audit, check, test or review accessibility, WCAG, contrast, keyboard use, focus, screen-reader names, alt text, forms or moving content on a page, and after building or changing a page. Uses brxprod/audit-accessibility (rendered HTML, Bricks settings, effects, Surfaces) plus a browser probe it returns for what only a browser can measure. For the rules to follow while building, see get-design-instructions; for general building and styling, the brxprod skill.
---

# BRXProd accessibility audit

**The rules for building accessibly are in `brxprod/get-design-instructions`
(section "Accessibility rules and checklist"). This skill is the procedure for
CHECKING a page and reporting honestly.** Target: WCAG 2.2 AA.

## 1. Run the PHP audit

Call `brxprod/audit-accessibility` with `{"postId": <id>}`. It needs no browser and
returns:

- `findings`: each with `rule`, `wcag`, `level` (`fail` / `warn` / `info`),
  `confidence` (`measured` or `heuristic`), `where`, `message`, `fix`.
- `effects`: every library effect the page uses and what it asks of accessibility.
- `surfaces`: Surface text/link contrast on solid colours.
- `notTested`: what this did not cover. Carry it into your answer.
- `probe`: a URL and a script for step 2.

It reads only the content saved on that page. Header and footer templates are other
posts: the probe covers those because it sees the whole rendered page.

## 2. Run the probe in a real browser

1. Open `probe.url` in a browser you can script (Claude in Chrome, Playwright). A
   page that is not published opens as a preview and needs the person to be signed
   in to WordPress in that browser.
2. Evaluate `probe.script` in the page. It is one expression that returns a
   **Promise** of an object with `findings`, `counts`, `notTested`, so **await it**:
   in Claude-in-Chrome's `javascript_tool` write `await (` + the script + `)`; run
   bare it returns `{}`. Playwright and Puppeteer `page.evaluate` await it by
   themselves. It reads the page and puts everything back.
3. Run it again with the window at **390 px** wide. Run it a third time with
   `prefers-reduced-motion` emulated if your browser tool can.
4. Pass `includeProbe: false` on later audit calls; you already have the script.

If there is no browser available, say so: the audit is then PHP-only and the
`notTested` list is long. Do not write your own measuring script and call it the probe.

## 3. Fix, then re-run

Fix what is yours to fix, in this order: `fail`, then `warn`. Use the finding's `fix`
and the design instructions' rules. Then run both steps again.

**Say, do not fix** (report to the person):
- Bricks behaviour a page cannot change: Accordion titles are `role="button"`, the
  image lightbox dialog has no `aria-modal`, the Slider has no setting for its name.
- A site title that is a development name, and a site language that does not match
  the copy (both live in WordPress Settings).
- `info` findings and every `heuristic` one: judge each, it is a pattern not a proof.
- A `--gsap-*` colour warning: run `brxprod/sync-gsap-theme-tokens` if the palette is
  settled, otherwise tell the person.

## 4. Report honestly

Your answer lists, in this order: what you fixed; what is still open, with where
(`where` gives the tag and the Bricks element id); what is for the person to decide;
and **what was not tested** (copy the `notTested` lists). Rules:

- **Automated results are not a compliance claim.** Never say a page "is accessible"
  or "passes WCAG". Say "no automated findings", and what was not tested.
- **Mark contrast over photographs and gradients as an estimate.** The probe labels
  it; keep the label.
- Report numbers the tools gave you (contrast ratios, sizes). Do not invent any.
- If a finding turned out wrong, say so and drop it. Do not pad the list.

## Things the audit cannot do

A real screen reader, zoom and text spacing, reduced motion actually in use, other
window sizes you did not run, forced-colours mode, menus and dialogs that were not
open, whether alt text names the right thing, and server-side validation of forms.
