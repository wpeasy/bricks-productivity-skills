---
name: brxprod-wordpress
description: WordPress-level operations on a site running the Bricks Productivity plugin (BRXProd) that neither Bricks nor WordPress's own abilities can do. Today that is permalinks: flush the rewrite rules when a new page, template, post type or taxonomy gives a 404, read the permalink structure, and set it (post-name). Use when a new page or template 404s, "flush permalinks", "refresh permalinks", pretty URLs or ?p=123 addresses, or setting the permalink structure. For the favicon use brxprod-site-icon.
---

# BRXProd: WordPress operations Bricks cannot do

Bricks' abilities cover pages, templates, menus, media and its own settings, and WordPress's own set (`core/get-site-info`, `core/settings-get`, `core/content-query`, …) only reads. Some everyday build operations are in neither. BRXProd adds them as abilities. **Use them; do not ask the person to click through wp-admin, and do not reach for `run-wp-cli` or `execute-php` (they are switched off by default and each call needs a person's approval).**

## Permalinks

| Ability | What it does | Group |
|---|---|---|
| `brxprod/get-permalinks` | The structure, which preset it is (plain, post-name, …, custom), whether pretty permalinks are on | Read-only tools |
| `brxprod/flush-permalinks` | Flush the rewrite rules (the same as saving Settings → Permalinks unchanged). `hard: true` also rewrites `.htaccess` on a writable Apache server | **Edit site content** |
| `brxprod/set-permalink-structure` | Change the structure: a preset (`post-name`, `month-and-name`, `day-and-name`, `numeric`, `plain`) or a custom one built from WordPress's tags | **Edit site content** |

All need an administrator (`manage_options`). If the writes are missing, `brxprod/get-context` names the group switch: tell the person, never turn it on yourself.

### When to flush

Flush **after** you create something that has its own address and then find it 404s, or a Bricks template condition does not match a new URL:

- a page, post or template you created or whose slug you changed;
- a custom post type or taxonomy registered by a snippet or plugin;
- a plugin that adds its own addresses was just activated.

Steps: `get-permalinks` (is it pretty? if it says **plain**, see below), then `flush-permalinks` (soft first), then load the address that failed and say what you saw. Only if a soft flush did not help, try `hard: true`, and say that on a server that is not Apache (nginx, Local) there is no `.htaccess` to rewrite.

A flush changes no address, so it needs no approval. Do not flush "just in case" after every edit.

### When the structure is Plain

`/?p=123` addresses break pretty links, many Bricks template conditions and some REST behaviour. On a **new** site, say so and offer `set-permalink-structure` with `post-name` (right for almost every site).

- **It changes every page and post address.** Old links stop working unless they are redirected: on a site with existing content or traffic, say so plainly and get a clear yes first. The call asks for approval anyway.
- It returns the previous structure. Put it back if asked.
- Refuse nothing silently: a structure without `%postname%` or `%post_id%`, with an unknown tag, or not starting with `/` is refused with the reason; fix the input, do not work round it.
- Check afterwards: load a page on the front end and report the new address.

## If an operation is not here

Say it cannot be done from the connection and tell the person where to do it in wp-admin. Do not claim it is done, and do not edit options through a code ability to get round a missing one.

Setting the favicon is its own skill: `brxprod-site-icon`.
