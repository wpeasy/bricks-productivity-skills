---
name: brxprod-site-icon
description: Set the site icon (the favicon in the browser tab) on a WordPress site running the Bricks Productivity plugin (BRXProd), which Bricks itself cannot do. Use when asked to set, change, check or remove the favicon or site icon, or after a logo mark has been approved and should become the favicon. Turns a logo mark (SVG or any image) into the square PNG WordPress needs, uploads it, and sets it with brxprod/set-site-icon.
---

# BRXProd: the site icon (favicon)

Bricks has no ability for the WordPress **Site Icon** (Settings → General → Site Icon). BRXProd adds two:

| Ability | What it does | Group |
|---|---|---|
| `brxprod/get-site-icon` | Is an icon set, which media-library image, its size, and what a new one must be | Read-only tools |
| `brxprod/set-site-icon` | Set it to a media-library image (`attachmentId`), or remove it (`remove: true`) | **Edit site content** (off by default; administrators only; the person approves each call) |

If `set-site-icon` is missing, `brxprod/get-context` names the group switch: tell the person, never turn it on yourself.

## What WordPress accepts (do not fight it)

- A **square** PNG, JPEG, GIF or WebP, **at least 512 × 512 pixels**. 512 × 512 is ideal.
- **Never an SVG.** WordPress's Site Icon picker does not take one, and the ability refuses it with that reason. Browsers show a tiny favicon, so give it a **mark** (the symbol alone), not the wordmark or a full logo.

## How to work

1. **Read first.** `brxprod/get-site-icon`. Say whether one is set.
2. **Pick the image.**
   - A square PNG of at least 512 px is already in the media library or supplied: use it (`bricks/find-media`).
   - Only an **SVG** mark exists (the usual case after `/brxp-moodboard`: `mockup/logo/logo-mark-*.svg`): render it to a PNG yourself. Do not redraw or recolour it.
     - Draw it on a **512 × 512** square (1024 if the tool allows, then scale down). Keep padding of about 10% so nothing touches the edge. Keep the mark's own colours; **transparent background** unless the mark only reads on a background, in which case say which colour you used.
     - Use whatever the machine has, in this order: `rsvg-convert -w 512 -h 512`, ImageMagick (`magick -background none -density 600 mark.svg -resize 512x512 icon.png`), Python with `cairosvg`, or a headless browser screenshot of the SVG on a 512 × 512 page. Look at the result before uploading.
     - If you cannot render it, say so and ask the person for a square PNG. Do not upload an SVG and hope.
3. **Upload** the PNG with `bricks/upload-media` (read it with `ability_info` first; the upload goes through the connection as base64, so keep the file small: a 512 px PNG of a simple mark is a few KB). Give it a title and alt text such as "Site icon". Note the attachment id it returns.
4. **Ask before changing the live site.** Say plainly what you will set and that every visitor sees it in their browser tab. The ability is destructive-annotated, so the person approves the call anyway.
5. **Set it.** `brxprod/set-site-icon` with `{"attachmentId": <id>}`. A refusal names the reason (not square, too small, an SVG): fix the image, do not work round it.
6. **Check.** `brxprod/get-site-icon` again and report the attachment, size and the icon URL. Tell the person browsers keep a favicon for a long time: check in a private window, or after clearing the cache. The ability returns the previous attachment id, so a change can be put back.

## Do not

- Do not upload an SVG as the site icon, or turn a wordmark into one.
- Do not redraw, recolour or crop a supplied logo to make the icon. Ask if the mark does not suit a square.
- Do not set the icon without telling the person, and do not turn on the Edit site content switch yourself.
- Do not say it is done until `get-site-icon` shows it, and do not promise the browser tab updates at once.
