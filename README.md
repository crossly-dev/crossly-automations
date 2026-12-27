<p align="center">
  <a href="https://crossly.net"><img src="https://crossly.net/logo.png" alt="Crossly" height="64"></a>
</p>
<h1 align="center">crossly-automations</h1>
<p align="center">Community automation recipes for Crossly: drop-in JSON rules for closet sharing, price drops, relisting and post-sale messages.</p>
<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/works-with-crossly.svg" alt="Works with Crossly" height="28"></a><br>
  <a href="https://github.com/crossly-dev/crossly-automations/blob/main/LICENSE"><img src="https://img.shields.io/github/license/crossly-dev/crossly-automations" alt="License"></a>
</p>
<p align="center">
  <a href="https://crossly.net/docs">Docs</a> ·
  <a href="https://crossly.net/docs/api-automation">Guide</a> ·
  <a href="https://crossly.net/register">Free account</a> ·
  <a href="https://github.com/crossly-dev">All Crossly repos</a>
</p>

## Quick start

**From the web app** (easiest):
1. Open [`/automation`](https://crossly.net/automation)
2. Click **Import**
3. Paste the JSON or upload the `.crossly-recipe.json` file
4. Click **Validate** → review → **Import**
5. By default the rule is imported **inactive** - flip it on when ready

**From the API** (for agents, scripts, CI):
```bash
curl -X POST https://crossly.net/api/automation/rules/import \
  -H "Authorization: Bearer $CROSSLY_PAT" \
  -H "Content-Type: application/json" \
  -d @recipes/poshmark/share-closet-9am.crossly-recipe.json
```

Add `?activate=true` to flip the rule on immediately instead of inactive.

## Overview

Drop-in automation recipes for [Crossly](https://crossly.net).
Each `.crossly-recipe.json` file is a portable recipe - paste it into the **Import** dialog at
`/automation`, or POST it to `/api/automation/rules/import`. No code, no setup.

Live demo: <https://crossly.net>
Schema reference: [`schema/automation-recipe.v1.json`](https://github.com/crossly-dev/crossly-automations/blob/main/schema/automation-recipe.v1.json)

## Browsing the library

Recipes live under [`recipes/`](https://github.com/crossly-dev/crossly-automations/tree/main/recipes), one folder per platform plus a
`multi/` folder for cross-platform recipes:

```
recipes/
├── poshmark/     share-closet-9am, send-offer-to-likers
├── depop/        refresh-listings-nightly
└── multi/        post-sale-thank-you, stale-listing-discount
```

Each file is a single recipe. Open it in your editor to see the trigger,
condition, action, and platform list at a glance.

## Contributing a recipe

We accept PRs. To submit:

1. Pick a folder under `recipes/` matching the platform (or `multi/` for
   cross-platform), and write your recipe as a `<slug>.crossly-recipe.json` file.
2. Validate it locally:
   ```bash
   node scripts/validate.mjs recipes/poshmark/your-recipe.crossly-recipe.json
   ```
3. Open a PR. The validate workflow runs on every PR and blocks merges if
   anything fails the schema.

### Naming

Use kebab-case slugs that describe what the recipe **does**, not what it's
called in your head, and end the file name in `.crossly-recipe.json`:
`share-closet-9am.crossly-recipe.json` ≫ `my-morning-thing.json`. The suffix is
what lets editors pick up the schema, and the validator rejects any recipe
file without it.

### Recipe shape (v1)

```jsonc
{
  "$schema": "https://crossly.net/schemas/automation-recipe-v1.json",
  "schemaVersion": 1,
  "name": "Share closet 9 AM",            // shown in the import preview
  "description": "Optional longer blurb",
  "trigger": {
    "type": "schedule.cron",
    "config": { "cron": "0 9 * * *", "timezone": "America/New_York" }
  },
  "condition": {                           // optional - omit to fire on every trigger
    "type": "listing.has_tag",
    "config": { "tag": "summer" }
  },
  "action": {
    "type": "listing.share_closet",
    "config": {}
  },
  "platforms": ["poshmark"],               // optional platform scope
  "metadata": {                            // optional, ignored by import
    "author": "@your-github",
    "tags": ["poshmark", "daily", "share"]
  }
}
```

Trigger / action / condition `type` values come from the live catalog. Read it
with your API key (Settings → API & developers → Personal Access Tokens on crossly.net):

```bash
curl https://crossly.net/api/v1/automation/catalog -H "Authorization: Bearer $CROSSLY_API_KEY"
```

or browse it in the app at [`/automation`](https://crossly.net/automation).

If your recipe uses a trigger or action that isn't in the catalog yet, open
an issue in the main `crossly` repo first - the recipe will be blocked from
merging here until the catalog ships.

## Links

- [Create a free Crossly account](https://crossly.net/register)
- [Automation API docs](https://crossly.net/docs/api-automation)
- [All Crossly developer tools](https://github.com/crossly-dev)

## License

MIT. Recipes contributed here are licensed under the same.

---

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/crossly.svg" alt="Crossly"></a>
</p>
<p align="center">
  <b>Crossly</b>: list once, sell everywhere.<br>
  <a href="https://crossly.net">Website</a> · <a href="https://crossly.net/docs">API docs</a> · <a href="https://github.com/crossly-dev/crossly-sdk">SDK</a> · <a href="https://github.com/crossly-dev/crossly-cli">CLI</a> · <a href="https://github.com/crossly-dev/crossly-mcp">MCP</a> · <a href="https://github.com/crossly-dev">All repos</a>
</p>
