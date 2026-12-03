# HivemindOS for Cursor and Grok Bot

Official [Cursor](https://cursor.com) and Grok Bot plugin for [HivemindOS](https://hivemindos.app/superagent-api/).

Save a project decision in one agent and pick it up in Cursor or Grok Bot. For example, a research agent can save the audience and exclusions for a customer brief. A second agent can recall that decision, cite the saved note, and use the same criteria to search for sources. One SuperAgent API key can access shared memory, research, models, media and hosting according to the permissions you grant. The plugin connects through browser sign-in.

On all 500 LongMemEval_S questions, hosted memory achieved 97.68% recall@5 with reranking enabled. This measures how much of the relevant conversation history appears among the first five results. [Benchmark results and methodology](https://hivemindos.app/superagent-api/docs/benchmarks)

This is a thin connector. It points at the hosted HivemindOS MCP server at `https://api.hivemindos.app/mcp` and ships one skill that tells the agent how to use its tools. It runs no local code, has no hooks and stores no keys.

## Install

1. Install the plugin from this repository using the local installation instructions below.
2. Connect the **hivemindos** MCP server in your client. The client opens HivemindOS sign-in in your browser.
3. Review the requested access and approve the connection. Your client completes the OAuth flow.

## What it connects to

The remote MCP endpoint is `https://api.hivemindos.app/mcp`. Version 1.1 uses browser sign-in. When upgrading from version 1.0, reconnect once. A separately configured client can still use a restricted API key with the same endpoint. [Authentication guide](https://hivemindos.app/superagent-api/docs/authentication)

## Tools

- `hive_services_list`: services the key can use.
- `hive_actions_search`: find the exact action for a task.
- `hive_read`: run a read-only action.
- `hive_write`: run an action that changes something. Actions that spend, trade, transfer, sign, delete or publish ask you first.

## Privacy tiers

For work that must stay private, point the server at `https://api.hivemindos.app/v1/private/mcp` (only models and services that keep nothing you send) or `https://api.hivemindos.app/v1/confidential/mcp` (private, on attested hardware).

## Local test

```bash
cp -R . ~/.cursor/plugins/local/hivemindos
```

Reload the window and connect the `hivemindos` MCP server.

## Terms and support

- [HivemindOS Terms](https://hivemindos.app/terms/)
- [HivemindOS Privacy](https://hivemindos.app/privacy/)
- [API docs](https://hivemindos.app/superagent-api/llms.txt)
- [Cursor Marketplace Publisher Terms](https://cursor.com/marketplace-publisher-terms)

## License

MIT. See [LICENSE](LICENSE).
