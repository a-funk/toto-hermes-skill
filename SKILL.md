---
name: toto
description: "Toto: agent-native task management — lists, items, metadata, search via REST API."
version: 1.0.0
author: Alex Funk
license: MIT
prerequisites:
  env_vars: [TOTO_URL, TOTO_TOKEN]
  commands: [curl]
metadata:
  hermes:
    tags: [Toto, Tasks, Productivity, Lists, Sync, Agents, REST]
---

# Toto — Agent-Native Task Management

Drive a Toto instance directly via its REST API using `curl`. No SDK, no MCP server, no extra dependencies.

Toto is the interaction layer for the human-agent world model: people and agents see the same tasks, act on them in real time, and the world evolves through their joint actions. This skill lets a Hermes agent participate in that shared state — creating lists, adding tasks, marking work in progress, marking work done, searching across everything, and attaching agent-native structured metadata to each item.

Project: <https://toto.tech>

## Setup

1. Sign in at your Toto instance (`https://toto.tech` for the hosted SaaS).
2. Go to **Settings → API Keys** and create a personal API key with `read` and `write` scopes.
3. Set the env vars (via `hermes setup` or your env config):

```
TOTO_URL=https://toto.tech
TOTO_TOKEN=toto_<your_key>
```

If you self-host, `TOTO_URL` is wherever your instance is reachable.

## API Basics

- **Base URL:** `$TOTO_URL` (e.g. `https://toto.tech`)
- **Auth header:** `Authorization: Bearer $TOTO_TOKEN` (Bearer prefix required, unlike Linear)
- **Content-Type:** `application/json` for all POST/PATCH/PUT bodies
- **All IDs are Hashid strings** (e.g. `MxbjVExn`, `dDnZ0nDq`) — never integers, even when FastAPI's auto-generated docs show `{"id": 1}` in batch examples
- **All list-write endpoints require `write` scope; reads need `read` scope.**

Base curl pattern:

```bash
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/lists" | python3 -m json.tool
```

## Status Enum

Every item has one of five status values:

| Status | Meaning |
|--------|---------|
| `pending` | Default state — not yet started |
| `in_progress` | Actively being worked on (animates a glow on the UI) |
| `done` | Completed (records `completed_at` + `completed_by`, animates completion) |
| `blocked` | Waiting on something external |
| `deferred` | Postponed |

The `done` transition is special: it records `completed_at` (UTC) and `completed_by` (the API key's owner name) on the item.

## Priority Enum

| Value | Meaning |
|-------|---------|
| `0` | None (default) |
| `1` | Low |
| `2` | Medium |
| `3` | High |

## Lists

### List all lists

```bash
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/lists" | python3 -m json.tool
```

Returns an array of lists owned by the authenticated user (including hidden ones).

### Get one list

```bash
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/lists/$LIST_ID" | python3 -m json.tool
```

### Create a list

```bash
curl -s -X POST "$TOTO_URL/api/lists" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Q2 Planning",
    "description": "Quarterly roadmap items",
    "default_category": "planning",
    "metadata": {"owner": "alex", "quarter": "Q2"}
  }' | python3 -m json.tool
```

`name` is required and truncated to 100 chars. Empty name → 422.

### Update a list

```bash
curl -s -X PATCH "$TOTO_URL/api/lists/$LIST_ID" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Renamed", "description": "New description"}' | python3 -m json.tool
```

Only fields you include are changed. Available fields: `name`, `description`, `visible`, `default_category`, `icon`, `color`, `parent_list_id`, `sort_order`, `layout_metadata`, `metadata`.

### Merge metadata into a list

```bash
curl -s -X PATCH "$TOTO_URL/api/lists/$LIST_ID/metadata" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"theme": "dark", "tags": ["ops"]}' | python3 -m json.tool
```

This merges into existing metadata rather than replacing. Set a key to `null` to delete it.

### Update layout metadata

```bash
curl -s -X PATCH "$TOTO_URL/api/lists/$LIST_ID/layout" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"cardColumns": 2, "cardGap": 12}' | python3 -m json.tool
```

`layout_metadata` controls per-list visual layout (card columns, gap, list span, height). 2KB cap. The layout endpoint **merges** rather than replaces.

### Hide / show a list

```bash
curl -s -X POST "$TOTO_URL/api/lists/$LIST_ID/hide" \
  -H "Authorization: Bearer $TOTO_TOKEN"

curl -s -X POST "$TOTO_URL/api/lists/$LIST_ID/show" \
  -H "Authorization: Bearer $TOTO_TOKEN"
```

### Delete a list

```bash
curl -s -X DELETE "$TOTO_URL/api/lists/$LIST_ID" \
  -H "Authorization: Bearer $TOTO_TOKEN"
```

Returns `{"ok": true}`. Deletes the list and all its items, creating sync tombstones for offline clients.

### Get child lists

```bash
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/lists/$LIST_ID/children" | python3 -m json.tool
```

## Items

### List items in a list (paginated, filterable)

```bash
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/lists/$LIST_ID/items?status=pending&priority=3&limit=50&offset=0&sort=priority" \
  | python3 -m json.tool
```

Query parameters:
- `status` — `pending | in_progress | done | blocked | deferred`
- `priority` — `0 | 1 | 2 | 3`
- `category` — freeform tag string
- `sort` — `priority | due_date | created_at | sort_order`
- `limit` — 1–200 (default 50)
- `offset` — pagination offset
- `due_before` / `due_after` — ISO 8601 date `YYYY-MM-DD`
- `search` — text search on `task` and `notes`

Returns: `{"items": [...], "total": N, "limit": L, "offset": O}`.

### Get one item

```bash
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/items/$ITEM_ID" | python3 -m json.tool
```

### Add an item

```bash
curl -s -X POST "$TOTO_URL/api/lists/$LIST_ID/items" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "task": "Investigate login bug",
    "description": "Users report intermittent SSO failures.\n\n- repro: ...\n- hypothesis: ...",
    "priority": 2,
    "category": "ops",
    "due_date": "2026-05-15",
    "metadata": {
      "component": "auth",
      "files": ["app/api/auth.py"],
      "keywords": ["sso", "session"],
      "scope": "backend",
      "intent": "Identify and document the root cause of intermittent SSO failures"
    }
  }' | python3 -m json.tool
```

Required: `task` (max 500 chars, **silently truncated** if longer — long task text loses its tail without warning).

### Edit an item

```bash
curl -s -X POST "$TOTO_URL/api/items/$ITEM_ID/edit" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"priority": 3, "description": "Updated context.", "metadata": {"obsidian": "Toto/plans/Login-Bug"}}' \
  | python3 -m json.tool
```

Only fields you include are changed. Note: `metadata` *replaces* the metadata object — to merge, fetch first then merge client-side, or use the list-level metadata merge endpoint for list metadata.

### Set status

```bash
curl -s -X POST "$TOTO_URL/api/items/$ITEM_ID/status" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "in_progress"}' | python3 -m json.tool
```

This is the **preferred** way to change status — it returns the single updated item.

### Mark done / undone (legacy)

```bash
curl -s -X POST "$TOTO_URL/api/items/$ITEM_ID/done" \
  -H "Authorization: Bearer $TOTO_TOKEN"
```

These return the **entire updated list of items** rather than the single item, which is why `POST /api/items/$ITEM_ID/status` (above) is preferred for agent use.

### Delete an item

```bash
curl -s -X POST "$TOTO_URL/api/items/$ITEM_ID/delete" \
  -H "Authorization: Bearer $TOTO_TOKEN"
```

Creates a sync tombstone. Returns the updated item list.

**Caution:** if the item has a sub-list, delete the sub-list first (`DELETE /api/lists/{sublist_id}`) before deleting the item. Deleting a parent item that still has a child sub-list can fail with 500 in some Toto deployments.

## Sub-lists

Items can have a sub-list of children for hierarchical work. Depth is **capped at 2 levels** — you can have a list → sub-list, but not list → sub-list → sub-sub-list.

### Create a sub-list for an item

```bash
curl -s -X POST "$TOTO_URL/api/items/$ITEM_ID/sublist" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Sub-tasks"}' | python3 -m json.tool
```

If you omit `name` (or pass `""`), it defaults to the parent item's task text.

### Get an item's sub-list and its children

```bash
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/items/$ITEM_ID/sublist" | python3 -m json.tool
```

Returns `{"list": {...}, "items": [...]}`.

### Expand a category to a sub-list

```bash
curl -s -X POST "$TOTO_URL/api/lists/$LIST_ID/items/$ITEM_ID/expand" \
  -H "Authorization: Bearer $TOTO_TOKEN"
```

Promotes an item's category tag into a child list and moves all sibling items with the same category into it.

## Search (cross-list)

```bash
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/search?q=login%20bug&limit=20" | python3 -m json.tool
```

Query parameters:
- `q` — required, 1–500 chars. Prefix with `regex:` for regex (`?q=regex:^TODO`) or `glob:` for glob (`?q=glob:fix-*-bug`).
- `field` — restrict to one field. Valid values: `task | description | notes | category`. Anything else returns 422.
- `list_id` — scope to a single list (encoded Hashid).
- `status`, `priority`, `category`, `due_before`, `due_after` — same semantics as item filters.
- `sort` — `relevance` or `created_at` (default `created_at`).
- `limit` — 1–200 (default 50). `offset` — pagination.
- `mode` — omit for normal search, or pass `mode=graph` for graph-aware ranking. **Note:** graph mode returns a different response shape with extra `nodes[]` and `clusters[]` arrays — don't assume the default shape.

## Batch operations

Batch endpoints are gated by the `BATCH_OPERATIONS` feature flag. On the hosted SaaS this is on; self-hosters may have it off — handle 4xx responses gracefully.

### Batch add items (max 50)

```bash
curl -s -X POST "$TOTO_URL/api/lists/$LIST_ID/items/batch" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {"task": "Read spec", "priority": 1, "metadata": {"scope": "docs"}},
      {"task": "Sketch design", "priority": 2, "metadata": {"scope": "design"}},
      {"task": "Write tests", "priority": 3, "metadata": {"scope": "test"}}
    ]
  }' | python3 -m json.tool
```

Returns `{"succeeded": [...], "failed": [...]}`.

### Batch set status (max 50)

```bash
curl -s -X PATCH "$TOTO_URL/api/batch/items/status" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "updates": [
      {"id": "dDnZ0nDq", "status": "done"},
      {"id": "nBPZNpxv", "status": "in_progress"}
    ]
  }' | python3 -m json.tool
```

**Important:** each `id` is the **encoded Hashid string** (e.g. `dDnZ0nDq`), even though FastAPI's auto-generated example documentation may show it as an int. Passing an int will 400.

### Batch delete (max 50)

```bash
curl -s -X POST "$TOTO_URL/api/batch/items/delete" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"item_ids": ["dDnZ0nDq", "nBPZNpxv"]}' | python3 -m json.tool
```

## Agent-Native Metadata Conventions

Toto items have a free-form `metadata` JSON object (10KB cap). Toto's UI and agent ecosystem follow these well-known keys — use them whenever they apply:

| Key | Type | Purpose |
|-----|------|---------|
| `component` | string | Subsystem name (e.g. `auth`, `sync-engine`) |
| `files` | string[] | Affected file paths, repo-relative |
| `keywords` | string[] | Domain-specific terms for reconciliation/search |
| `scope` | string | One of `backend`, `frontend`, `schema`, `infra`, `test`, `docs`, `design`, `ux`, `ui`, `sync`, `mcp`, `desktop` |
| `intent` | string | One observable, falsifiable sentence — what done looks like |
| `obsidian` | string \| string[] | Vault-relative path(s) — UI renders as a clickable Obsidian deep-link icon |

**Always set `metadata.obsidian` rather than embedding `obsidian://` URLs inside the description** — the UI special-cases that field and the URL gets rendered as an icon link automatically.

The `toto_*` prefix is reserved for Toto's internal use; don't write keys starting with `toto_`.

## Pagination

All paginated endpoints accept `limit` (1–200, default 50) and `offset` (default 0). Responses include the actual `limit` and `offset` echoed back so you can reconstruct the next-page request.

```bash
# Page 1
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/lists/$LIST_ID/items?limit=50&offset=0" | python3 -m json.tool

# Page 2
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/lists/$LIST_ID/items?limit=50&offset=50" | python3 -m json.tool
```

## Rate Limits

Toto's hosted SaaS is rate-limited via Redis. There is no published per-key quota; expect HTTP 429 under abusive load and back off with exponential delay (start at 1s, double up to 30s). Self-hosted instances may have different limits or none at all.

## Typical Workflows

### Add a quick task

Find the user's most recent or active list, then add one item:

```bash
LIST_ID=$(curl -s -H "Authorization: Bearer $TOTO_TOKEN" "$TOTO_URL/api/lists" \
  | python3 -c "import sys, json; print(json.load(sys.stdin)[0]['id'])")

curl -s -X POST "$TOTO_URL/api/lists/$LIST_ID/items" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"task": "Reply to Andrew"}'
```

### Plan a feature (recommended pattern)

Create a dedicated list, then batch-add 3–12 subtasks with full descriptions and metadata:

```bash
# 1. Create the list
LIST_ID=$(curl -s -X POST "$TOTO_URL/api/lists" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Auth refresh — May 2026"}' | python3 -c "import sys, json; print(json.load(sys.stdin)['id'])")

# 2. Batch add subtasks
curl -s -X POST "$TOTO_URL/api/lists/$LIST_ID/items/batch" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {"task": "Audit current session storage", "description": "Map all session-token paths.", "priority": 2, "metadata": {"component": "auth", "scope": "backend", "intent": "Complete inventory of session persistence sites exists"}},
      {"task": "Design new token rotation", "description": "Propose rotation cadence and revoke flow.", "priority": 3, "metadata": {"component": "auth", "scope": "design", "intent": "Reviewable design doc with chosen approach exists"}},
      {"task": "Implement rotation endpoint", "description": "Add POST /api/auth/rotate and tests.", "priority": 3, "metadata": {"component": "auth", "scope": "backend", "files": ["app/api/auth.py"], "intent": "POST /api/auth/rotate returns 200 in tests"}}
    ]
  }'
```

### Track progress (start → done)

When the agent begins a subtask, mark it `in_progress` (this triggers a glow animation on Toto's UI). When it finishes, mark `done` (triggers completion animation). **Never create a task and immediately mark it done** — the user watches the dashboard live and needs to see the work happen.

```bash
curl -s -X POST "$TOTO_URL/api/items/$ITEM_ID/status" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "in_progress"}'

# ... do the work ...

curl -s -X POST "$TOTO_URL/api/items/$ITEM_ID/status" \
  -H "Authorization: Bearer $TOTO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "done"}'
```

### Find what to work on

```bash
# Highest-priority pending items across all lists
curl -s -H "Authorization: Bearer $TOTO_TOKEN" \
  "$TOTO_URL/api/search?q=glob:*&status=pending&priority=3&sort=created_at&limit=10" \
  | python3 -m json.tool
```

## Rules

- Always use `terminal` + `curl` for API calls — never `web_extract` or `browser`.
- Always check the HTTP status code — Toto returns standard 4xx/5xx with JSON bodies.
- **Every task gets its own list** — don't dump items into a generic "default" list. The user reviews lists as scoped contexts.
- **Always include rich descriptions and metadata** on tasks the user will see — bare titles are unacceptable. Aim for 2–4 sentences in `description` plus the well-known metadata keys.
- **`task` is silently truncated at 500 chars** — keep titles short (3–8 words) and put detail in `description`.
- **`due_date` must be strict ISO 8601 `YYYY-MM-DD`** — no time component, no slashes.
- **Use `metadata.obsidian` for Obsidian links** — never embed `obsidian://` URLs in descriptions.
- **Prefer `POST /api/items/{id}/status`** over the legacy `/done` and `/undone` convenience endpoints.
- **Never create a task and immediately mark it done** — the user watches a live dashboard.
- IDs are Hashid strings (e.g. `MxbjVExn`), not ints. Anywhere FastAPI's auto-generated example shows `{"id": 1}`, that example is wrong for runtime.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| 401 Unauthorized | `TOTO_TOKEN` invalid, expired, or missing — regenerate in Settings → API Keys |
| 403 Insufficient scope | Token has wrong scope. Need `read` for GETs, `write` for POSTs/PATCHes/DELETEs, `admin` for admin endpoints |
| 404 Not found | Either the ID is wrong, or you don't own that list/item. Toto scopes everything per-user. |
| 422 on list create | `name` is empty or missing |
| 422 on item create | `task` is empty, or `priority` is outside 0–3, or `due_date` is malformed |
| 422 on status set | Status value not in `{pending, in_progress, done, blocked, deferred}` |
| 422 on search | `field` not in `{task, description, notes, category}`, or `sort` not in `{relevance, created_at}` |
| 400 on batch ops | One of the IDs in the payload was malformed (probably an int instead of a Hashid string) |
| Feature-flag error on batch | Self-hosted deployment has `BATCH_OPERATIONS` off — fall back to per-item endpoints |
| 429 Too Many Requests | Back off exponentially — start 1s, double up to 30s |
| Wrong instance | Verify `TOTO_URL` matches the URL in your browser. Hosted SaaS is `https://toto.tech`. |
