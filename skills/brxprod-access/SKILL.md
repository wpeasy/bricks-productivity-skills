---
name: brxprod-access
description: Switch BRXProd on or off for everyone, for a WordPress role (such as Editor) or for one person on a site running the Bricks Productivity plugin, and say whether a role or person has access. Use when asked who can use BRXProd, to disable or enable it for everyone or for a role, to give or take away one person's access, or to check whether a role has access. This is BRXProd's own Access switch; for what a role can do inside the Bricks builder, use the brxprod-roles skill.
---

# BRXProd: who may use the plugin

BRXProd has its own on/off switch per role and per person (Settings → Access). It is **separate from Bricks builder
access**. A role needs both: Bricks builder access (`brxprod-roles`) to open the builder, and BRXProd access to
use BRXProd in it. With restriction **off** (the default) everyone with Bricks builder access may use BRXProd.

Use these abilities. Do not edit the `abp_access` option, and do not use the REST route by hand.

| Ability | What it does | Group |
|---|---|---|
| `brxprod/get-access` | The whole picture: restriction on or off, each role (users, allowed, why), personal Allow/Block overrides, and whether you are allowed | Read-only tools |
| `brxprod/check-access` | Does a `role` or a `user` (id or login) have access now, and why | Read-only tools |
| `brxprod/set-access-mode` | `everyone` (restriction off) or `administrators_only` ("disable all") | **Edit access** |
| `brxprod/set-role-access` | `{"roles": {"editor": true, "author": false}}` | **Edit access** |
| `brxprod/set-user-access` | `user`, and `access`: `allow`, `block` or `inherit` | **Edit access** |

All of them need an administrator (`manage_options`). The three writes are in their own **Edit access** group
(Settings → AI abilities), **off by default**. If they are missing, `brxprod/get-context` names the switch: tell the person,
never turn it on yourself.

## The rules the site enforces (do not try to get round them)

- The **Administrator** role always has access and cannot be switched off. One administrator can be blocked by a personal Block, never **you**, and never the **last allowed administrator**.
- **Contributor** and **Subscriber** can never have access (no role switch, no personal Allow) while restriction is on.
- Turning restriction on for the first time blocks Editor, Author, Contributor and Subscriber; custom roles start on.
- A person with several roles keeps access if any one role is on. A personal Allow or Block beats their roles.
- Client Feedback contributors are exempt from this switch altogether.
- `ABP_ACCESS_DISABLE` in wp-config.php ignores the whole thing: the emergency way back in. Tell the person about it after a change.

## How to work

1. **Read first.** `brxprod/get-access`. Say in plain words where things stand: on or off, which roles are on, who has an override.
2. **Know what they mean:**
   - "Disable for everyone" = `set-access-mode` with `administrators_only`. Say that **administrators keep access** (the site requires it), and that anyone with their own Allow keeps it too.
   - "Enable for everyone" = `set-access-mode` with `everyone` (restriction off).
   - "Enable for editors" = `set-role-access` `{"editor": true}`. If restriction was off, this **turns it on**, which takes access from the roles not enabled. Say so.
   - "Does the editor role have access?" = `check-access` with `role`. For one person use `user`; a person can differ from their role.
3. **Preview, then ask.** Every write is a preview first: it returns who would **lose** and who would **gain** access, with counts, and a `confirmToken`. Show that, in plain words, and get a clear yes. Then send the **same call again** with `apply: true` and that `confirmToken`. The token is single use, lasts ten minutes and is tied to that exact change: a call with `apply: true` and no valid token is refused, and so is a token from before the settings changed (preview again).
4. **Check the result.** Call `check-access` (or `get-access`) again and report what is true now, not what you intended.
5. **Say what is separate.** If they wanted a role to *work in the builder* and it still cannot, that is Bricks builder access: use `brxprod-roles`. Never change that from here.

## Do not

- Do not apply without a preview the person has seen, and never invent or reuse a `confirmToken`.
- Do not try to switch on Contributor or Subscriber, block an administrator role, or work round a refusal: report it.
- Do not use this to hide the plugin from someone because of a disagreement you were not asked about. Change only what was asked.
- Do not turn on the Edit access switch, or set `ABP_ACCESS_DISABLE`, yourself.
