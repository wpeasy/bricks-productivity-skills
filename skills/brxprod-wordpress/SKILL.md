---
name: brxprod-wordpress
description: WordPress-level operations on a site running the Bricks Productivity plugin (BRXProd) that neither Bricks nor WordPress's own abilities can do. Permalinks (flush the rewrite rules when a new page, template, post type or taxonomy gives a 404; read and set the structure) and content items (create and edit entries of a custom post type such as project, team member or testimonial, with categories, featured image and custom fields, without enabling the type in Bricks). Use when a new page 404s, "flush permalinks", when asked to add projects, team members, testimonials or posts, or when bricks/create-post says a post type is not enabled for Bricks. For the favicon use brxprod-site-icon.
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

## Content items: custom post types that Bricks does not build

`bricks/create-post` only creates posts of the types ticked under **Bricks → Settings → General → Post types**, and its error says to enable the type there. **Do not.** Enabling a type makes every entry buildable: each entry's admin-bar button then opens an empty item in the builder instead of the Single template that actually lays it out. That is a site-wide decision, never a way past a tool error.

| Ability | What it does | Group |
|---|---|---|
| `brxprod/get-content-types` | Every post type an item can be saved as: **`bricksManaged`**, what it supports, its taxonomies, its registered custom fields | Read-only tools |
| `brxprod/get-content-item` | One item's fields, before you change it | Read-only tools |
| `brxprod/save-term` | Create or update a category, tag or any term (an existing name is returned, not duplicated) | **Edit site content** |
| `brxprod/save-content-item` | Create or update one item: title, slug, status, content, excerpt, parent, menuOrder, featuredImage, terms, meta | **Edit site content** |

### Which one is it?

Call `get-content-types`, find the type, and read `bricksManaged`:

- **true: a Bricks page.** Each item is designed in the builder. Use `bricks/create-post` and the Bricks element abilities.
- **false: a content item.** Entries are filled in (title, text, image, fields) and shown by a Single template or a query loop. Use `save-content-item`. This is what projects, team members and testimonials usually are.
- **Not sure** (the plan or the person has not said)? Ask: "Is each one designed on its own page in Bricks, or filled in and shown by a template?" If they want each designed on its own, **they** decide whether to enable the type in Bricks; say what changes (the builder button opens each entry) and let them do it or say yes.

### A new custom post type and its fields

Register the post type and its fields with the **Meta Box abilities** when the site has them (`ability_find` "meta box"; read each with `ability_info`). Use a **field** for a value that belongs to one item, and a **taxonomy** when items are grouped or filtered (create its terms with `save-term`). A Single template for the type needs a `postType` condition. **After adding a post type, call `brxprod/flush-permalinks`**, or every item shows "not found". Never tick the type under Bricks → Settings → General → Post types to create posts.

### Creating content items

1. `get-content-types`: confirm the type, its `supports` (an image needs `thumbnail`), its `taxonomies` and its `customFields`.
2. Terms first if you need them: `save-term` (or send `createTerms: true` with the item).
3. Images: find or import them first (`bricks/find-media`, `bricks/upload-media`, `brxprod/import-unsplash-photo`) and use the attachment id as `featuredImage`.
4. `save-content-item` with `postType` and the fields. **Create as `draft` unless the person asked for them live**; publish only when told to. One call per item; the answer gives the permalink.
5. Check: load one on the front end (or `get-content-item`) and say what you saw. If its address 404s, `flush-permalinks`.
6. Custom fields: only the keys the type registers (see `customFields`), or plain non-protected keys the person named. Keys that start with `_` and anything Bricks owns are refused: a Bricks layout is edited with the Bricks abilities, never through meta.
7. Say what you made, in what status, and which template or query loop will show it. If there is none, say that nothing displays them yet.

An update changes only the fields you send and returns the previous values, so a change can be put back. Read the item with `get-content-item` first.

## If an operation is not here

Say it cannot be done from the connection and tell the person where to do it in wp-admin. Do not claim it is done, and do not edit options through a code ability to get round a missing one.

Setting the favicon is its own skill: `brxprod-site-icon`.
