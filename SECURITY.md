# Security

## Reporting a vulnerability

Report a vulnerability privately, through GitHub's private vulnerability
reporting: the **Report a vulnerability** button on this repository's
**Security** tab. Please do not open a public issue or pull request for it.

If you cannot use GitHub, email support@lenz.io and ask for a private channel.
Leave the details out of that first email.

Include what you found, how to reproduce it, and what an attacker could do with
it. We will acknowledge the report, keep you informed while we investigate, and
credit you in the fix unless you ask us not to.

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
