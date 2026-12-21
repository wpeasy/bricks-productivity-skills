---
name: brxprod-gsap
description: Add, change, update, remove and uninstall GSAP animation effects and shader backgrounds on a Bricks site running the Bricks Productivity plugin (BRXProd) — hover, scroll, entrance, cursor and navigation effects from the gsap.brxprod.com library, and animated WebGL backgrounds. Use when asked to animate an element, add a hover or scroll effect, make a button or heading do something, add a shader or animated background, tune an effect's options, see where effects are used, update effects, or remove or uninstall one. Never write GSAP by hand on such a site. For general building and styling, use the brxprod skill.
---

# BRXProd effects: GSAP and shaders

BRXProd bundles a library of verified GSAP effects. **Use it instead of writing GSAP,
pasting library code into a snippet, or fetching the website.** An effect is three things
that must stay together: a published Fluent snippet, a locked global class `brxp-fx-<id>`
that carries its CSS and is the JavaScript's selector, and (on the element) that class plus
its option attributes. The abilities below keep them together; a hand-built effect skips the
per-effect init marker and the shared GSAP Loader and behaves differently.

The plugin also bundles **shaders** (animated WebGL backgrounds, and image and logo
effects), covered in [Shaders](#shaders) below. `brxprod/list-effects` lists both
families in one place, with what is installed and what has an update; filter by
`kind` (`gsap` or `shader`) or `category`, or pass `id` for one in full.

Bricks has no equivalent, so none of Bricks' own abilities replace these. Generic element
work (structure, text, other styling) is still Bricks'; see the `brxprod` skill.

## Before anything: `brxprod/get-gsap-status`

Call it first. It never fails because the feature is off; it says so, and says what to do:

- `featureOn: false` — the user has not switched on **Settings → Features → Effects**
  (off by default, per user). Ask them to. Do not work around it. The shader abilities
  need the same switch and answer `effects_off` without it.
- `fluentSnippets: false` — Fluent Snippets must be installed and active. Ask.
- `outdated` — installed effects behind the bundled version: run `update-gsap-effects`.

If these abilities are missing from your tool list, the **Effects** group is off
(**Settings → AI Settings → WordPress Abilities**; before 1.5.9 the tab is **AI Tools**). `brxprod/get-context` names the switch
under `abilityGroups`. Tell the user; do not report a fault.

## The nine GSAP abilities

| ability | for |
|---|---|
| `get-gsap-status` | ready? switch, Fluent, loader, catalogue version, installed and outdated |
| `get-gsap-effects` | list (filter by `category` or `search`), or one effect in full with `id`: options, claims, target note, required inner classes, CSS |
| `get-gsap-effect-usage` | every element on every page, template, header and footer that carries an effect |
| `install-gsap-effect` | snippet + loader + plugin lines + global class, in one idempotent step |
| `update-gsap-effects` | refresh outdated effects (one `id`, or all outdated); elements keep their class and options |
| `uninstall-gsap-effect` | remove snippet and class; refuses while elements use it; `force` strips them first |
| `apply-gsap-effect` | put an effect on an element, with options; installs it first if needed |
| `set-gsap-effect-options` | change the options of an effect already on an element |
| `remove-gsap-effect` | take an effect off one element |

All of them need the same permissions as the builder's GSAP Effects window (`unfiltered_html`,
`install_plugins`, Bricks create-global-classes and code execution), and the element ones also
need to be allowed to edit that post with Bricks.

## Things that go wrong, and what to do

- **T-04 Masked Line Reveal clips the tails of letters** (g, y, j) because the theme trims text with `text-box`. Set `text-box: normal` on those headings (in their class CSS) after applying the effect.
- **SCR-13 Infinite Marquee needs two global classes with exactly these names:** `marquee-wrapper` on the parent and `marquee-item` on each item. Create them and apply them before the effect.
- **There is no effect for an image accordion.** Hand-written GSAP is never allowed, so build it with Bricks' nestable Accordion and CSS (class CSS with `brxprod/set-class-css`), and say so.
- **Sliders:** an effect must not transform the slides of a Bricks slider (it measures their positions). Put it on an element inside the slide.

## Choosing an effect

1. `get-gsap-effects` with a `category` (`buttons`, `text`, `media`, `svg`, `boxes`,
   `entrances`, `scroll`, `cursor`, `desktop-nav`, `mobile-nav`), or with `search` (words
   that must all appear, such as `parallax hover`). Read `whatItDoes`, `trigger` and `role`.
2. `get-gsap-effects` with the `id` for the full entry. **Read `target` and `markupNotes`
   before applying**: they say which element it goes on and what must be inside it.
3. The `role` decides where the class goes:
   - `self` — on the button, heading or text itself.
   - `container` — on the wrapper; the effect animates what is **inside** it. The children must be
     real elements (Divs, cards, list items). **A container effect cannot work on bare Image
     elements** — an `<img>` cannot hold the layer the effect adds. Wrap each image in a Div with
     the **global class** `gsap-box` (create it as a Bricks global class if the site lacks it; never type it into the plain
     "CSS classes" box, which the editor does not show). `apply-gsap-effect` warns about both an empty container and bare images.
   - an effect may also name `requiredClasses` — an inner element with that class (for example
     `card-caption`). The apply result warns when it is missing.

## Applying and options

```
apply-gsap-effect { postId, elementId, id: "BOX-16", options: { "data-box-16-trigger": "both" } }
```

- `area` is `content` (default), `header` or `footer`. Find `elementId` with Bricks' own page read.
- **Options are the effect's own `data-*` attributes**, and only the ones `get-gsap-effects`
  lists for that effect (not deprecated, not a child marker). Types and `choices` are enforced. An
  empty string or `null` removes the attribute so the effect default applies again. Write only
  what the user asked to change.
- **Make the effects follow the site's palette first.** The `--gsap-*` theme tokens ship as generic light-theme colours (a blue accent, a white surface). Once the palette is settled, call `brxprod/sync-gsap-theme-tokens`: it points every token still holding that default at the site's colours and leaves any the owner changed. Do it before overriding colours effect by effect.
- **Read `accessibility` in the `apply-gsap-effect` result.** It says whether the effect moves on its own, how it can be paused, whether it follows the pointer or changes text, and gives notes to act on or pass to the person. It is read from the effect's definition, not tested.
- **Styling is not an option.** Colours, sizes and radii are CSS variables (`--gsap-<id>-…`) on the
  effect's class `brxp-fx-<id>`, with site-wide `--gsap-*` theme tokens as the fallback. Edit the class's
  variables with Bricks' own abilities; never restyle by editing the snippet.
- **Clashes.** Effects declare what they take over (`claims`). If another effect on the element — or a
  page-wide claim elsewhere on the page — clashes, `apply-gsap-effect` answers `claim_clash` with the
  effects named. **Stop and tell the user.** Retry with `acknowledgeClashes: true` only when they agree.
- **Never edit text on an element that has an effect in the canvas.** The editor keeps effect elements
  non-editable on purpose (clicking in and typing saved the effect's own markup into the content). Text is
  changed in the element's settings, which is what a Bricks ability writes.

## Updating, removing, uninstalling

- `remove-gsap-effect` takes it off one element and clears its own option attributes (they are namespaced per
  effect, so other effects' and the user's attributes are untouched). The effect stays installed.
- `uninstall-gsap-effect` removes it from the site. If elements still use it you get `effect_in_use` with the
  places: **list them to the user and ask** before using `force: true`, which strips every one. It refuses even
  with `force` when a Bricks **component** uses the effect (these abilities do not edit components); the user
  removes it there in the builder. The shared GSAP Loader is never removed. Not reversible.
- Do not remove an effect to "reset" it: `update-gsap-effects` or `install-gsap-effect` refresh it in place.

## Shaders

A shader is a `<canvas>` placed inside an element as its background, driven by a preset
the plugin keeps in one snippet. Never write or edit that snippet or the canvas by hand.

| ability | for |
|---|---|
| `list-effects` | find shaders (`kind: "shader"`, ids like `shad-ptr-04`); with `id`, the options: each data attribute's type, default and range |
| `apply-shader-effect` | put a shader on an element, or change the one there; installs it first if needed |
| `remove-shader-effect` | take the canvas off an element; the shader stays installed |
| `install-shader-effect` | install or refresh a shader without touching a page; publishes code on the live site |
| `audit-shader-effects` | installed shaders, where each is used, and canvases naming a shader that is not installed |
| `uninstall-shader-effect` | remove one; refuses while pages use it (`effect_in_use`) |

- Categories: `background-pointer`, `background-continuous`, `background-combo`, `images`
  (the page's own images) and `logos` (inline SVG). An image or logo effect draws over the
  picture itself, so read the entry before choosing the element.
- `apply-shader-effect { postId, elementId, id, options, hue }`, with `area` `content`
  (default), `header` or `footer`. **One shader per element**: applying again replaces its
  preset and options, which is also how you change colours or speed, or swap shaders.
  A colour is any CSS colour or a variable such as `var(--brxp-primary)`; `hue` (0–360)
  rotates the whole preset. Numbers outside their range are clamped.
- `install-shader-effect` and `apply-shader-effect` publish code on the live site: do it
  when the user asked for it.
- `uninstall-shader-effect` with `force` leaves those canvases drawing nothing. **List the
  places and ask first.** It refuses while a component uses the shader.
- A shader animates in the browser: say plainly that you did not watch it run.

## After you write

- **An editor tab that is already open on the same page or class list overwrites what you wrote on its next save**
  (Bricks saves the whole list). Tell the user to reload the editor.
- Class creation and the page write go through Bricks' own save, so Bricks' own change tracking is fine, but a
  write is not proof the effect runs. To confirm, render the front end (`brxprod/render-frontend-html`) and, for
  anything scroll- or hover-driven, say plainly that you did not watch it animate unless you did.
- Report what changed: effect id, class, element ids, options, any `warnings`.
