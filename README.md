# Bricks Productivity skills

Agent skills for working on a WordPress site running **Bricks Builder** with the
[Bricks Productivity](https://wpeasy.au) plugin (BRXProd).

These are plain markdown. They carry YAML frontmatter so Claude Code loads them
as skills, but the frontmatter is inert to anything else — any agent, MCP client
or human can read the file directly.

## What these are for

The plugin registers a set of WordPress **abilities**, so an AI agent can work on
a site through the Abilities API / MCP rather than through the builder UI. The
abilities give an agent the tools. These skills give it the house standards:
which framework's tokens a site is using, what the BRXProd classes do, what the
Style Guide page will and will not let you overwrite.

## They delegate to Bricks first

Bricks 2.4+ ships its own agent layer — ~176 `bricks/…` abilities and its own
skills — and **that layer is the authority on Bricks itself**: element structure,
page edits, HTML/CSS conversion, global classes and variables, theme styles, the
save pipeline, render verification.

Nothing here restates any of it. A second, unversioned account of Bricks'
contract would drift on every Bricks release and would be worse than none. Rule 1
of the skill is to read Bricks' own guidance and load the relevant Bricks skill
before writing anything; the rest covers only what the plugin adds.

The precedence runs: **Bricks' own tooling** decides how a write happens, the
**site's own design instructions** (written by its owner, and readable through
`brxprod/get-design-instructions`) decide what to write, and the skill covers
only what neither has already said. Two opposite starting sets ship with the
plugin — one that keeps styling in CSS, one that requires everything to land in
Bricks' own controls — so the skill tells an agent to read them rather than
assume which applies.

## Skills

| skill | covers |
|---|---|
| [`brxprod`](skills/brxprod/SKILL.md) | delegating to Bricks; reading the site's own design instructions and following them; identifying which token framework a site runs; BRXProd rails, corner and utility classes; painting panels with the Surface classes and re-theming a site (e.g. to dark) through the Surface colours, page included; setting brand colours; filing new classes under AI or Utilities; Unsplash photos; the managed Style Guide page; verifying front-end markup inside nestable elements; storing, reading and fixing snippets; reading and changing the prompts the plugin's AI Completion uses |
| [`brxprod-gsap`](skills/brxprod-gsap/SKILL.md) | the plugin's effects — GSAP animation and shader backgrounds: finding, installing, applying, tuning, updating and removing them |
| [`brxprod-notes`](skills/brxprod-notes/SKILL.md) | builder notes — reading, adding, editing, ticking off and deleting them at site, page, element or personal scope, and managing note groups |
| [`brxprod-feedback`](skills/brxprod-feedback/SKILL.md) | the client-feedback desk — triaging what clients left on the live site: status, assignment, replies (client-visible or internal), draft sharing and page approval, review rounds, contributors and invites |
| [`brxprod-accessibility`](skills/brxprod-accessibility/SKILL.md) | auditing a page's accessibility with `brxprod/audit-accessibility` and its browser probe, fixing what it finds, and reporting honestly about what was not tested |
| [`brxprod-roles`](skills/brxprod-roles/SKILL.md) | giving a WordPress role (default Editor, never Subscriber) safe Bricks builder access: a "Builder (no deleting)" level that can build and edit pages but not delete or change shared classes, templates, components or the design system; it then asks whether the role should also use BRXProd |
| [`brxprod-access`](skills/brxprod-access/SKILL.md) | BRXProd's own Access switch: checking whether a role or person may use the plugin, and switching it on or off for everyone, a role or one person, previewing first and applying with a single-use confirm token |
| [`brxprod-site-icon`](skills/brxprod-site-icon/SKILL.md) | setting the WordPress Site Icon (the favicon), which Bricks cannot do: turning a logo mark into the square PNG WordPress needs, uploading it, and setting it with `brxprod/set-site-icon` |
| [`brxprod-wordpress`](skills/brxprod-wordpress/SKILL.md) | WordPress operations that neither Bricks nor WordPress's own abilities cover: flushing the permalinks when a new page or template 404s, reading the permalink structure, and setting it (post-name); the home for further WordPress-level abilities as they are added |

**Why four and not one.** Effects, notes and client feedback are the parts of this
plugin that Bricks has no equivalent for, so they need none of the "defer to
Bricks' own abilities" material that dominates the first file — which makes each
genuinely self-contained rather than a slice with ragged edges. Notes and
feedback are split from each other because they are different jobs with
different authority: anyone who can edit a page can keep notes on it, while the
feedback desk — replying to clients, inviting and removing them — is the team's.
A skill is matched to a task by its description, and a description spanning
both loads less reliably than two focused ones. Everything else is one job —
building and styling on a BRXProd site — and stays together.

## Installing

Copy the skill folders into wherever your agent loads skills from. For Claude
Code, that is `.claude/skills/` in a project or `~/.claude/skills/` globally:

```bash
git clone https://github.com/wpeasy/bricks-productivity-skills.git
cp -r bricks-productivity-skills/skills/* ~/.claude/skills/
```

Take just one if that is all you need — they do not depend on each other.

Or read any `SKILL.md` directly and paste the parts you need — they are
written to be useful that way too.

## Requirements

The skills assume the site can actually reach the abilities:

- **WordPress 6.9+** — where the Abilities API landed in core. On older
  WordPress the plugin registers nothing.
- **Bricks Productivity**, with **Settings → AI Settings → WordPress Abilities**
  turned on (the tab is **AI Tools** before 1.5.9). It ships **off**, and each group
  under it (reads, snippet install, snippet create, AI prompt edits, Surface edits,
  Unsplash photos, effects, notes, feedback) is its own switch. Reads are on by
  default; every other group has to be enabled deliberately, and notes and feedback
  need Pro. The skills describe plugin **1.5.13**; an older site lacks some abilities.
- **Bricks 2.4+** for Bricks' own abilities, which the skill delegates to.

If an ability a skill mentions is missing, its group is switched off. That is
the intended behaviour, not a fault — `brxprod/get-context` reports which
groups are on, so an agent can name the switch rather than report a bug.

## Contributing

Corrections welcome, particularly anywhere a skill says something that is no
longer true of the current plugin or Bricks release. The skills name abilities
directly, so they need updating whenever that surface changes. Please cite what you
checked — these files are meant to be grounded in observed behaviour rather than
assumption, and a plausible-sounding correction that nobody verified is the
failure mode they exist to avoid.

## Licence

MIT — see [LICENSE](LICENSE). The plugin itself is licensed separately.
