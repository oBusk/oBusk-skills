# @oBusk/oBusk-skills

Personal collection of agent skills, installable with [`pnpx skills`](https://npmx.dev/package/skills).

## Before you use them

These skills are written for my own projects and encode my preferences, such as
pnpm, Vercel and [`@obusk/pnpm-plugin-defaults`](https://www.npmjs.com/package/@obusk/pnpm-plugin-defaults).
They change whenever my preferences do, without versions or a changelog. Fork
the repository if you want something stable or want different defaults.

A skill is instructions that your agent follows with your permissions, so read
one before you install it. `nextjs-project-checkup` and `vercel-bot-policy` can
use your logged-in Vercel CLI. They are told to ask before changing anything,
but approved firewall changes are live at once.

## Install

```bash
# Browse and pick a skill interactively
pnpx skills add oBusk/oBusk-skills

# Install a specific skill directly
pnpx skills add oBusk/oBusk-skills --skill nextjs-project-checkup
```

## Install as a Claude plugin

The repository is also a plugin marketplace, with every skill in one plugin
called `obusk-skills`. Skills installed this way are prefixed with the plugin
name, like `/obusk-skills:agents-md`.

To get the skills in every Claude Code cloud session, add `oBusk/oBusk-skills` as a
marketplace at [claude.ai/customize/plugins](https://claude.ai/customize/plugins),
turn on the plugin, and start a new session. Turn on **Sync automatically** for
the marketplace to pick up changes on each push to `main`.

To install in the terminal instead:

```bash
claude plugin marketplace add oBusk/oBusk-skills
claude plugin install obusk-skills@obusk-skills
```

## Install in Antigravity

Local (App, CLI, IDE):

```bash
agy plugin install https://github.com/oBusk/oBusk-skills
```

Or clone the repository and point `~/.gemini/config/skills.json` at its `skills/`
directory so `git pull` picks up changes without reinstalling:

```json
{
  "entries": [{ "path": "~/path/to/oBusk-skills/skills" }]
}
```

Cloud (Remote Agents): custom GitHub plugins aren't supported there yet, so
upload each folder under `skills/` via **Plugins → Skills → + (Add Skill)**.
Uploaded skills are stored on your Google account across all remote sessions;
re-upload a folder after editing it.

## Use without installing

Generate a prompt for one skill, or start a supported coding agent with it directly, without writing any files to the project:

```bash
pnpx skills use oBusk/oBusk-skills@nextjs-project-checkup | claude

pnpx skills use oBusk/oBusk-skills --skill nextjs-project-checkup --agent claude-code
```

## Skills

| Skill | What it does |
| --- | --- |
| [`nextjs-project-checkup`](skills/nextjs-project-checkup/) | Hygiene checkup for a Next.js project on Vercel — deps, audit, Tailwind v4, ESLint, pnpm toolchain, tsconfig, CI, Web Analytics, Fluid Compute |
| [`agents-md`](skills/agents-md/) | Create or update AGENTS.md and CLAUDE.md — the Next.js managed block, the @AGENTS.md reference, and the shared pnpm and code-comment sections |
| [`vercel-bot-policy`](skills/vercel-bot-policy/) | Bot and crawler policy — robots and Content-Signal, AI crawlers, Bot Protection, scanner denies, rate limiting |
| [`from-scratch`](skills/from-scratch/) | Compares the current work, a branch, a PR or a path with a fresh design made from the goal alone, to find structure left over from the iterations |
| [`review-updates`](skills/review-updates/) | Investigates dependency updates, pending or already applied — what breaks here, what we gain, and how to split the work into commits and sessions |

## Structure

Each skill lives in its own directory under `skills/`, with a `SKILL.md`
containing YAML frontmatter (`name`, `description`) and instructions in the
body.

`.claude-plugin/` holds the Claude Code plugin and marketplace manifests.
`.antigravity-plugin/plugin.json` is the Antigravity plugin manifest. Neither
`plugin.json` has a `version` on purpose: without one, every commit counts as
an update.

```
.antigravity-plugin/
  plugin.json
.claude-plugin/
  marketplace.json
  plugin.json
skills/
  nextjs-project-checkup/
    SKILL.md
```

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md`.
2. Give it a specific `description` — it's what discovery matches against.
3. Add it to the table above.

## Contributing

[Issues](https://github.com/oBusk/oBusk-skills/issues) and pull requests that
fix something wrong or outdated are welcome. For a new skill or a different
preference, a fork is usually the better home.

## License

[MIT-0](LICENSE). Copy, change and reuse anything here, no attribution needed.
