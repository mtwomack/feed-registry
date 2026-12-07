# Feed Registry

A single-page tool for defining **feed types**: the prompt an agent runs, the fields a consumer must send, how results are keyed and indexed in Redis, and who is entitled to see them.

It runs entirely in the browser. There is no server yet: edits are kept in the browser's local storage, and the whole registry can be viewed and copied as `feed_registry.json`.

## Files

| File | What it is |
|---|---|
| `feed_registry.html` | The app: HTML, CSS and JavaScript in one file. Open it in Chrome or Edge. |
| `feed_registry.json` | The current registry, keyed by feed type. This is the format a backend or index script would read. |

## Using it

1. Open `feed_registry.html` in a browser.
2. The main screen lists every feed (active first). Click a row to edit it, or **+ New Feed** to add one.
3. **View feed_registry.json** shows the full registry with a Copy button.
4. **Consumer guide** shows, for each active feed, the payload to send, example code (curl, Python, agent/MCP) and a payload checker.

Changes are saved in the browser you're using. To share them, copy the JSON from **View feed_registry.json** into `feed_registry.json` and commit it.

## What a feed defines

| Setting | Meaning |
|---|---|
| Feed Type | Unique name, e.g. `bios_insights`. Fixed once saved. |
| Active | Inactive feeds are kept but agents don't run them. |
| Redis namespace | Always `bios_feed_<name>`. Results are stored under it. |
| Fields | The payload consumers send (the `key_schema`). Each field can be **In key**, **Required**, **Sortable** and **Searchable text**. |
| Result expiry (TTL) | Hours a result is kept, or empty for no expiry. |
| Access | Entitlements: In key fields mapped to fields of the user's `bios_users:<soeid>` document. |
| Preset Name | The agent that runs the prompt. |
| Prompt template | The prompt, with `{field}` placeholders filled from the payload. |

## Redis conventions

- **Record key:** `<namespace>:<In key values joined by |>`, values trimmed and lowercased, e.g. `bios_feed_insights:1000123456|acme europe gmbh|de|1000654321`.
- **Index:** `idx:<namespace>` on JSON documents with prefix `<namespace>:`. Every In key field is a `TAG` (optionally `SORTABLE`); Searchable text adds a `TEXT` field named `<field>_text`. Fields outside the key are stored but not indexed.
- **Index definition:** each feed's `redis.index` in `feed_registry.json` is generated from its settings and maps directly onto `FT.CREATE`. Never edit it by hand.
- **Changing key fields or the namespace** changes every record key. The app warns on save; the backend should drop the index with its documents (`FT.DROPINDEX … DD`) and rebuild it.
- **Access:** documents at `bios_users:<soeid>`. Mappable fields: `companies.gfcid`, `companies.country`, `sectors.sector`, `sectors.region`, each used at most once per feed. Searches are narrowed to the user's values; submitting a value the user isn't entitled to returns 403. No document, or an empty list, means no access.

## Status

Prototype. Not yet connected to Postgres or Redis; the Redis commands shown in the app describe what the backend will do.
