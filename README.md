# toto-hermes-skill

A [Hermes Agent](https://hermes-agent.nousresearch.com) skill that gives any Hermes user the full [Toto](https://toto.tech) REST API as native, LLM-callable tools.

After installing, a Hermes agent can:

- Create and manage task lists
- Add, edit, batch-create, and delete items
- Transition items through `pending → in_progress → done`
- Attach agent-native structured metadata (`component`, `files`, `intent`, `obsidian`, …)
- Search across every list, with text / regex / glob / graph modes
- Build hierarchical work via sub-lists

…all from any Hermes session — Telegram, Discord, Slack, CLI, web — with no extra dependencies beyond `curl`.

## Install

### Option A — drop-in (recommended for now)

```bash
git clone https://github.com/a-funk/toto-hermes-skill \
  ~/.hermes/skills/productivity/toto
```

Hermes auto-discovers the skill on next session start.

### Option B — Hermes hub (once promoted upstream)

```bash
hermes skills install official/productivity/toto
```

*(Pending PR to `NousResearch/hermes-agent`.)*

## Configure

Set two environment variables:

```bash
export TOTO_URL=https://toto.tech     # or your self-hosted instance
export TOTO_TOKEN=toto_<your_key>
```

Get a token from **Settings → API Keys** in your Toto instance. The skill needs `read` and `write` scopes; `admin` is not required.

You can also set them via Hermes' own setup wizard (`hermes setup`) if your version uses `~/.hermes/.env`.

## Verify

```bash
TOTO_URL=https://toto.tech TOTO_TOKEN=toto_xxx bash tests/smoke.sh
```

Runs a full lifecycle smoke test against the live API: list create → item add → batch add → status transitions → search → sublist → batch ops → cleanup. Exits 0 on success.

## Skill vs MCP

Toto also has a [Model Context Protocol](https://modelcontextprotocol.io) server. **Both** integrations work with Hermes (Hermes is an MCP client) — pick based on what you want:

|              | This skill                                       | Toto MCP server                          |
|--------------|--------------------------------------------------|------------------------------------------|
| Setup        | drop a Markdown file in a directory              | run a separate Python process            |
| Auth scope   | one API key with `read` + `write`                | one API key with `read` + `write`        |
| LLM surface  | curated curl recipes + workflow guidance         | generic JSON-RPC tool list               |
| Agent UX     | Toto-specific patterns (priority, status, metadata conventions, batch endpoints) | uniform with all your other MCP tools |
| Best for     | you want one Hermes session to drive Toto well   | you already run MCP for everything       |

They use the same auth model, so it is safe to install both — they just produce slightly different tool surfaces inside the LLM context.

## What's inside

```
toto-hermes-skill/
├── SKILL.md            # the skill itself — Hermes reads this
├── README.md           # this file
├── LICENSE             # MIT
├── .gitignore
└── tests/
    └── smoke.sh        # full lifecycle live-API test
```

The directory layout matches Hermes' canonical `skills/<category>/<skill>/` shape so the eventual upstream PR is a one-for-one drop.

## License

MIT — see [LICENSE](./LICENSE).

## Links

- [Hermes Agent](https://hermes-agent.nousresearch.com) — the agent this skill plugs into
- [Toto](https://toto.tech) — the task system this skill drives
- [agentskills.io](https://agentskills.io) — the open standard the skill format follows
