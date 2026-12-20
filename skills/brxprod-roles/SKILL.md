---
name: brxprod-roles
description: Give a WordPress role (default Editor) safe Bricks Builder access on a site running the Bricks Productivity plugin (BRXProd) — a custom builder access level that lets people build and edit pages (add elements, components, templates, styling) but not delete anything or change the site-wide design system. Use when asked to give editors, authors or another role access to the Bricks builder, create a custom Bricks capability or access level, restrict what a role can do in Bricks, or set up a client or content team to build without breaking things. Never Subscribers, never administrators, never code execution.
---

# BRXProd: builder access for a role

Bricks lets a role into the builder through **one access level**: `bricks_full_access`,
`bricks_edit_content` (text only), or a **custom level** you define. A custom level is a strict
**allow-list**: every permission not listed is denied. This skill defines one such level, "Builder
(no deleting)", and assigns it to a role. It uses Bricks' own abilities; BRXProd adds none.

Do not use `bricks/set-global-settings` for this, and do not invent permission keys. Read the
site's list first: the per-element keys (`add_element_<name>`, `edit_element_<name>`) are
generated from the elements installed, so they differ per site and per Bricks version.

## Rules (not negotiable)

- **Never create a role.** The person picks an existing role: a default one or a custom one. **Default to `editor`.**
- **Never Subscribers.** Refuse `subscriber` (and any role that cannot edit content, below), and say why. Never `administrator` either (Bricks always gives it full access and the ability will not write it).
- **Never turn on code execution or SVG upload**, and never change WordPress's own role capabilities. Those are separate switches (`bricks_execute_code`, `bricks_upload_svg`) outside this allow-list. If asked, say they are a manual decision in Bricks > Settings > Builder access.
- **The change is the person's decision.** Say what you are about to grant, to which role, and get a yes before writing. Report the before and after.

## Before anything: is it possible?

1. The abilities `bricks/list-builder-permissions`, `bricks/upsert-builder-capability` and `bricks/set-builder-role-access` are **off by default** (Bricks > AI). If one is off, follow the `bricks-ai-tab` skill and ask the person before switching it on.
2. Call `bricks/list-builder-permissions`. Keep `permissionSections` (the allowed keys), `capabilities` and `roleAccess` (what each role has now, so you can report it).
3. **Does the role edit content at all?** The role needs WordPress's own content capabilities (`edit_pages`, plus `edit_others_pages` if they edit other people's pages, `publish_pages` to publish, `upload_files` for media), or Bricks will still refuse them on a given page. Check with `brxprod/run-wp-cli` (`wp role get <role>`) when it is available, otherwise ask. A role with none of these (Subscriber, or Contributor who cannot publish) is not what this is for: say so and stop, or tell them what the role lacks.
4. Ask which **post types** they may build (`access_builder_<post_type>`, only the ones in `permissionSections.access_builder`; usually Pages, plus Posts if the site builds them). Ask nothing else up front: the defaults below are the answer.

## The level: "Builder (no deleting)"

Id `brxp_builder_access`, label `Builder (no deleting)`. If it already exists, read it and **update** it rather than creating another; report what differs.

**On.** Keep only keys that exist in `permissionSections`:

| Area | Permissions |
|---|---|
| Post types | `access_builder_<type>` for each type chosen |
| Add and edit elements | every `add_element_<name>` and `edit_element_<name>` **except `code`** |
| Element settings | `access_element_content`, `access_element_styles`, `access_element_hide`, `access_element_conditions`, `access_element_interactions`, `access_query_loop_builder` |
| Element handling | `duplicate_elements`, `move_elements`, `copy_paste_elements`, `copy_paste_element_styles`, `copy_paste_element_conditions`, `copy_paste_element_interactions`, `copy_paste_element_attributes`, `pin_unpin_elements` |
| Components | `insert_components`, `set_component_props`, `create_components` |
| Templates | `insert_templates`, `access_remote_templates` |
| Classes | `access_class_manager`, `assign_unassign_global_classes`, `copy_paste_global_classes_styles`, `create_global_classes`, `access_pseudo_selectors` |
| Page | `access_page_settings`, `access_revisions` |
| Drafts (only if listed) | `access_page_drafts`, `publish_drafts`, `share_review_links` |

**Off (leave out):**

- **Anything that deletes:** `delete_elements`, `delete_components`, `delete_templates`, `delete_global_classes`, `delete_revisions`.
- **Import and export:** `import_export_templates`, `import_export_components`.
- **Changes that reach every page:** `edit_global_classes`, `lock_unlock_global_classes`, `edit_components`, `create_templates`, `edit_templates`, `access_template_settings`, `access_remote_components`.
- **The design system:** `edit_color_palettes`, `access_variable_manager`, `access_theme_styles`, `access_font_manager`, `access_icon_manager`, `access_breakpoints_manager`, `access_query_manager`, `access_filter_manager`, `manage_global_elements`.
- **Builder administration:** `access_builder_interface_manager`, `manage_builder_interface_profiles`, `access_site_versions` (site versions).

Plain-English meaning, for explaining it: *Edit CSS* is the Style tab and custom CSS of one element. *Edit global classes* changes a class that many elements share, so it changes every page using it. Assigning or adding a class is safe; editing one is not. Editing a template or a component also changes every page that uses it.

```json
{"ability_name": "bricks/upsert-builder-capability",
 "parameters": {"id": "brxp_builder_access", "label": "Builder (no deleting)",
   "description": "Build and edit pages, insert templates and components. Cannot delete, and cannot change shared classes, templates, components or the design system.",
   "permissions": ["access_builder_page", "..."]}}
```
```json
{"ability_name": "bricks/set-builder-role-access", "parameters": {"roleAccess": {"editor": "brxp_builder_access"}}}
```

These are long-tail abilities: if the direct tool is not there, call them through `mcp-adapter-execute-ability`.

## The follow-up question (always ask it)

After the defaults, ask once: **"Anything else to switch on?"** and offer, in plain words:

- Edit shared classes (`edit_global_classes`, `lock_unlock_global_classes`)
- Edit templates, such as the header and footer (`create_templates`, `edit_templates`, `access_template_settings`)
- Edit shared components (`edit_components`)
- Delete things (name which: elements, components, templates, classes, revisions)
- Import and export
- Colours, variables, theme styles, fonts, icons or breakpoints (each is its own permission)
- The Code element (`add_element_code`, `edit_element_code`). Say Bricks only runs code that a person with the separate execute-code switch signed, so on its own it does nothing dangerous, but it stays out by default.

Add only what they pick. For anything that **deletes** or **changes every page** (shared classes, templates, components, design system), say in one line what it can break before adding it, and get a clear yes.

## After writing

1. Call `bricks/list-builder-permissions` again and confirm the level holds exactly what you meant and the role points at it. Report **before** (`beforeSnapshot`) and **after**.
2. If a test user with that role exists, check as them rather than trusting the write: `wp eval 'wp_set_current_user(<id>); echo json_encode(\Bricks\Builder_Permissions::get_current_user_permissions());'` through `brxprod/run-wp-cli` if available. Never create a user for this.
4. **BRXProd access (ask, do not assume).** A role also needs **BRXProd access** (Settings → Access) to use BRXProd in the builder. It is a separate switch, handled by the `brxprod-access` skill. Call `brxprod/check-access` with the `role` and say where it stands:
   - **Restriction is off:** the role already has BRXProd access.
   - **Restriction is on and the role is blocked:** say so.

   Then ask once: **"Should this role also be able to use BRXProd?"** Many people want Bricks access only, so never assume either answer. On a yes or a no, follow `brxprod-access` for **this role** (do not ask which role again): preview, show who would gain or lose access, get a clear yes, apply, check. Two cases need care:
   - If restriction is **off**, a "no" switches it **on**, which takes BRXProd away from every role that is not enabled. Say so and ask again before going ahead.
   - If the **Edit access** group (Settings → AI abilities) is off, name that switch, do not turn it on, and carry on with the report.

   Contributor and Subscriber were already refused, so this step never applies to them.
5. **Tell them what Bricks cannot stop**, in plain words:
   - WordPress itself still lets an Editor trash and delete pages. Bricks permissions do not cover that, and this skill does not change WordPress's roles. If they want it closed, that is a role-capability change for them to decide.
   - Per-element permissions (delete, duplicate, move, style) are enforced by the builder screen and by the MCP abilities. They guide people; they are not a wall against someone sending a save request by hand. The permissions that guard shared things (classes, templates, theme styles, palettes, variables, fonts, icons, component import and export, page and template settings) are checked on the server.

## Do not

- Do not create or rename roles, or edit WordPress capabilities.
- Do not assign the level before creating it, or send a key that is not in `permissionSections`.
- Do not change BRXProd access without asking the question in step 4 and following `brxprod-access`.
- Do not touch `bricks_execute_code`, `bricks_upload_svg`, `bricks_bypass_maintenance` or `bricks_form_submission_access`.
- Do not widen the level without being asked, and do not call it "safe": say what it allows.
