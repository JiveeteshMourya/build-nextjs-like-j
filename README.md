# build-nextjs-like-j

Agent skills that make an AI coding agent build Next.js App Router apps the way J does, one practice per skill. They assume Next.js, TypeScript and Tailwind CSS.

They work in Claude Code as a plugin, and in Cursor, Codex, GitHub Copilot, Gemini CLI and other agents through the [skills CLI](https://github.com/vercel-labs/skills).

## Skills

| Skill                                                | What it does                                                                                                                                                                                                                                                                                                       |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [folder-structure](skills/folder-structure/SKILL.md) | Says where every file goes. `src/app` holds routes only, `src/client` the UI, `src/server` the backend and `src/shared` the code both sides use. Each feature is a page file plus sections and components, and code stays at the narrowest level that uses it.                                                     |
| [i18n](skills/i18n/SKILL.md)                         | Runs multilingual apps. The primary language is served at `/` and each secondary one under `/<locale>/` with its own slugs. Each language gets a route group, all copy lives in `src/client/i18n/<locale>/`, the URL is the only language state, and links, hreflang and the sitemap come from one route registry. |
| [page-rendering](skills/page-rendering/SKILL.md)     | Picks SSG, ISR or SSR for each page. Public pages are saved on the server and rebuilt on a timer or right after an edit, and only pages that differ per request use SSR. A backend that can't be reached never fails the build, and on the live server the last good page stays up.                                |

The agent loads a skill by itself when a task matches its `description`. To call one directly in Claude Code, type `/build-nextjs-like-j:i18n` if you installed the plugin, or `/i18n` if you used the skills CLI.

## Install

### Claude Code

This repository is its own plugin marketplace. In a session, run:

```text
/plugin marketplace add JiveeteshMourya/build-nextjs-like-j
/plugin install build-nextjs-like-j@build-nextjs-like-j
```

From a shell:

```bash
claude plugin marketplace add JiveeteshMourya/build-nextjs-like-j
claude plugin install build-nextjs-like-j@build-nextjs-like-j
```

Add `--scope project` to the install command to turn the plugin on for everyone who works in a repository.

### Any agent, with the skills CLI

In the project that should use the skills, run:

```bash
pnpm dlx skills@latest add JiveeteshMourya/build-nextjs-like-j
```

The CLI asks which skills and agents to install for. It puts the skills in `.agents/skills/`, links them into each agent's folder (`.claude/skills/` for Claude Code) and records the commit it installed in `skills-lock.json`. Useful flags:

- `--skill i18n` installs only that skill.
- `-a cursor` installs for one agent. Other names include `claude-code`, `codex`, `github-copilot` and `gemini-cli`.
- `-g` installs for your user, in every project, instead of the current one.
- `-y` skips the prompts.

Commit `skills-lock.json`. If the skill files themselves aren't committed, anyone who clones the project installs them with:

```bash
pnpm dlx skills@latest install
```

This installs the commits recorded in the lockfile. `npx skills@latest` works the same as `pnpm dlx skills@latest`.

## Update

### Claude Code

Installed plugin skills live in your user folder (`~/.claude/plugins/cache/`), not in each project, so one update covers every project on the machine.

```bash
claude plugin update build-nextjs-like-j@build-nextjs-like-j
```

Or in a session: `/plugin` → **Marketplaces** → `build-nextjs-like-j` → **Update marketplace**. Then run `/reload-plugins` or start a new session.

`/plugin marketplace update build-nextjs-like-j` on its own only refreshes the catalog and leaves the installed skills where they are. To update at the start of every session, turn on auto-update for this marketplace in `/plugin` → **Marketplaces**. It is off by default for marketplaces Anthropic doesn't publish.

The plugin has no `version` field, so every new commit counts as a new version.

### skills CLI

To update every project skill to its latest commit, run the following and commit the updated `skills-lock.json`:

```bash
pnpm dlx skills@latest update -p
```

Use `-g` in place of `-p` for skills installed with `-g`.

## Repository layout

```text
.claude-plugin/
├── plugin.json          plugin manifest: name, description, author, repository
└── marketplace.json     marketplace catalog that lists this repo as its one plugin
skills/
└── <skill>/SKILL.md     one folder per skill, where both Claude Code and the skills CLI find it
```

## Adding a skill

1. Create `skills/<name>/SKILL.md` with frontmatter:
   - `name`: the folder name. Lowercase letters, numbers and hyphens, at most 64 characters.
   - `description`: third person, says what the skill does and when to use it, under 1024 characters. It decides when the agent loads the skill, so name the tasks that should trigger it.
2. Keep to one practice per skill, and keep the body minimal: it loads into the agent's context every time the skill runs. If a rule belongs to another skill, point to that skill instead of repeating it.
3. Add a row to the Skills table.
4. Try it from your clone with `claude --plugin-dir <path-to-clone>`, and run `/reload-plugins` after each edit.
5. Check the manifests with `claude plugin validate .`.
6. Commit and push. Updates follow commits, so there is no version to bump. Don't add `version` to `plugin.json`: Claude Code would then skip new commits until the version changed.
