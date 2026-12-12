# kosha-discovery

kosha tells your agent which model to use and what it costs, across AI providers and local runtimes.
Install, quick start and the provider table are in the [README](https://github.com/sriinnu/kosha-discovery#readme).

## Guides

- [Release Runbook](Release-Runbook)
- [Release Tags](Release-Tags)
- [Troubleshooting](Troubleshooting)

## Reference

| | |
|---|---|
| [Credentials](Credentials) | Env vars, CLI tools, and config files for every provider |
| [CLI](CLI) | Commands, flags, examples |
| [HTTP API](HTTP-API) | Endpoints, parameters, response schemas |
| [MCP Server](MCP-Server) | Tools, protocol negotiation, client setup |
| [Configuration](Configuration) | Aliases, routing, enrichment, programmatic config |
| [Architecture](Architecture) | Discovery flow, module map, adding providers |
| [Resilience](Resilience) | Circuit breakers, stale cache, health |
| [Operations](Operations) | Deployment sizing, metrics, spend ledger, recovery recipes |
| [Security](Security) | Threat catalogue, runtime scanning, pre-commit hook |
| [Discovery Plane v1](Discovery-Plane-v1) | Stable daemon contract (deltas, SSE watch, binding hints) |
| [Skill Reference](Skill-Reference) | The whole surface on one page, written for agents |
| [Changelog](Changelog) | What changed in each release |

## What changed in the catalog

Each weekly snapshot's [release notes](https://github.com/sriinnu/kosha-discovery/releases) list new models, repricings, deprecations and removals since the previous one.

---

Reference pages are mirrored from [`docs/`](https://github.com/sriinnu/kosha-discovery/tree/main/docs) on every push to `main` — edit them there. Guides live only in this wiki and can be edited here.
