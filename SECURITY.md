# Security

## Reporting a vulnerability

Email support@lenz.io. Please do not open a public issue or pull request for it.

Say what you found, how to reproduce it, and what an attacker could do with it.

## Scope

This repository holds setup files and the Claude Code plugin, not the server.
In scope:

- the files here: the plugin (`plugins/lenz/`), the config files (`.mcp.json`,
  `server.json`) and the setup instructions in the README;
- the hosted Lenz MCP server at `https://lenz.io/mcp`, which Lenz runs: how it
  signs callers in, what it sends to the Lenz API, and what its result card
  shows.

Report problems with the Lenz API or the lenz.io site the same way; we will
route them.

## Supported versions

The hosted server is always the current version, and fixes ship there. Plugin
fixes land on `main` with a new plugin version. Older plugin versions are not
patched.
