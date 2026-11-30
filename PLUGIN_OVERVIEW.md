# Durable memory for BB threads

A thread's context is lost when it is compacted or archived. Noema is a memory cortex you run yourself, and this plugin gives every BB thread native tools to search it, write to it, and follow what it learned.

Nothing is hosted: the plugin talks to your own Noema server over its Streamable HTTP MCP endpoint.

## Tools

Memory work, as native agent tools:

- `cortex_search` — full-text, semantic or hybrid search over traces.
- `cortex_context` — resolve several task queries in one call, alongside the cortex's active preferences.
- `cortex_recall` — read one trace in full.
- `cortex_list` — filter traces by type, author, tag, origin or archive state.
- `cortex_remember` — create one trace: fact, decision, preference, context, skill, intent, observation, note.
- `cortex_remember_many` — atomic batch create, up to 16 traces.
- `cortex_update`, `cortex_append`, `cortex_tags`, `cortex_vote`, `cortex_similar`, `cortex_history`, `cortex_lineage`, `cortex_resolve`, `cortex_archive` — edit, tag, rank, trace and retire what is stored.

`cortex_call` is a raw passthrough, so every tool a cortex exposes — maintainer, curator, federation, and anything a future Noema release adds — stays reachable without waiting for a plugin release.

## What it needs

A running Noema server (`noema serve --cortex CORTEX --transport http`, where CORTEX is the cortex name) and its URL in settings. Multiple cortexes can be addressed by name, and role endpoints let different tools talk to different cortices.
