# Claude Model Router — 60s Tech

**English** | [Italiano](README.it.md)

A free Claude Code plugin to use the right model for each task: **Haiku** to search and do mechanical work, **Sonnet** to build, **Opus** only to decide hard problems.

> Important: a skill alone **does not change the model of the main conversation**. Routing works by delegating to three subagents that declare their own `model:`.

## Install in one command

Requires Claude Code **v2.1.292 or later** for the one-command form:

```bash
claude plugin install claude-model-router --marketplace 60stech/claude-model-router
```

Older Claude Code versions: add the marketplace once, then install by plugin id:

```bash
claude plugin marketplace add 60stech/claude-model-router
claude plugin install claude-model-router@60stech
```

Then start Claude Code and try a read-only test:

```text
/claude-model-router:model-router find where login is handled. Search only, do not modify files.
```

Expected: the work is delegated to the Haiku scout (`claude-model-router:scout-haiku`), because it is a low-ambiguity search.

Update later with:

```bash
claude plugin update claude-model-router@60stech
```

## Alternative: skill only with npx skills

If you only want the routing rules as a skill, without the three subagents:

```bash
npx skills add 60stech/claude-model-router --skill model-router -a claude-code
```

Note: the skill alone cannot switch models. Without the plugin agents, Claude can only apply the rules to subagents you already have. The plugin install above is the complete setup.

## What's inside

```text
.claude-plugin/plugin.json        plugin manifest (name, version 0.2.0)
.claude-plugin/marketplace.json   marketplace catalog listing this plugin
skills/model-router/SKILL.md      routing and escalation rules
agents/scout-haiku.md             Haiku, effort low, read-only (Read/Glob/Grep)
agents/builder-sonnet.md          Sonnet, effort medium, implementation and tests
agents/architect-opus.md          Opus, effort high, architecture/security/hard debugging
settings.example.json             optional safety default for other subagents
LICENSE                           MIT
```

No scripts, no hooks, no MCP servers, no network calls: Markdown instructions plus JSON manifests only.

## Verify a skill/plugin before installing it

A skill or plugin is not just documentation: it is instructions your agent will follow, and some packages also include scripts, hooks or broad tool permissions. Before installing this plugin — or any other — run this checklist:

1. **Read every file first.** Open the manifests, `SKILL.md` and each agent file. Here everything is Markdown plus JSON: no executable scripts, no installers, no hooks, no MCP servers.
2. **Check the declared tools.** `scout-haiku` is read-only (Read/Glob/Grep), `builder-sonnet` can edit and run tests (Edit/Write/Bash), `architect-opus` can run Bash for analysis. If a package asks for broader tools than its job needs, do not install it until you understand why. Remember Bash is powerful: approve commands one by one until you trust the behavior in your project.
3. **Look for red flags.** Search the files for: requests for API keys, passwords or tokens; instructions to send code or data to external services; download-and-run commands; instructions to disable permissions, ignore safety rules or hide actions from you; obfuscated or encoded text you cannot read. Any of these is a reason to stop and ask, not to install.
4. **Check the source.** Prefer a public repository you can inspect: publisher, commit history, releases, license. This plugin is published at https://github.com/60stech/claude-model-router under the MIT license; pin a release/tag when you want a fixed version instead of the latest commit.
5. **Install in a test project first**, ideally a Git repository, and back up any existing `.claude` configuration. Never merge settings blindly.
6. **Run a read-only test first** (above) and confirm no files change. Then try one small task and review the Git diff before accepting any change.
7. **Keep human review.** Tool limits reduce risk but do not replace Claude Code permissions, Git and your own review. Never paste secrets or personal data into a prompt just because a cheaper model handles it.

If anything in a skill/plugin cannot be explained in plain words — what it does, which tools it needs, where data goes — treat it as untrusted and do not install it.

## Safety default for other subagents

The three plugin agents declare their own model. For any other subagent without a `model:` line, merge this into your Claude Code settings so it does not inherit Opus from the main conversation (see `settings.example.json`):

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "sonnet"
  }
}
```

Do not overwrite an existing `settings.json`: compare keys and merge only the `env` part you need.

## How to use it

Let the skill decide:

```text
Use model-router: find every place where we read the DATABASE_URL variable. Search only, no changes.
```

```text
Use model-router: fix the failing test in tests/login.test.ts and re-run only that test.
```

```text
Use model-router: evaluate moving sessions to Redis. Analysis and risks first, no changes.
```

Or ask for an agent directly:

```text
Use claude-model-router:scout-haiku to search...
Use claude-model-router:builder-sonnet to implement...
Use claude-model-router:architect-opus to analyze...
```

## Practical rule

| Task | Model | Examples |
|---|---|---|
| Search, list, classify | Haiku | grep, logs, renames, formatting, triage |
| Build and fix | Sonnet | standard features, bug fixes, refactoring, tests, normal review |
| Decide hard problems | Opus | architecture, security, debugging with many hypotheses, irreversible choices |

Start low and escalate only when needed: Haiku weak or stuck → Sonnet; Sonnet stuck or high risk → Opus with the context already narrowed down.

Never Haiku for a security audit or architectural decisions. Never Opus to rename variables or find a file.

## Savings: an honest caveat

With a hypothetical mix of 40% simple tasks, 45% medium and 15% complex, some routing skills estimate about 59% lower cost than always using the strongest model. That is not a promise: the result depends on your real mix, plan prices/limits, context length and **rework** — the work you redo if a cheaper model gets it wrong.

## Uninstall

```bash
claude plugin uninstall claude-model-router@60stech
```

If you added `CLAUDE_CODE_SUBAGENT_MODEL` to your settings, remove only that key. If you installed the skill-only variant with `npx skills`, remove it with `npx skills remove model-router`.

## Sources

Original 60s Tech content, based on documented Claude Code plugin behavior (https://code.claude.com/docs/en/plugins/publish). Always check the current Anthropic documentation for model names, limits and prices on your plan.
