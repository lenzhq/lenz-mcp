# Lenz for Claude Code

Lenz checks the factual claims and citations in a draft or an answer against independent sources (Framing → Research → Panel Review → Conclusion): returning a verdict, confidence, reasoning, and sources for each claim.

This plugin adds the Lenz server (`https://lenz.io/mcp`) and the `lenz-fact-check` skill. Install it:

```bash
claude plugin marketplace add lenzhq/lenz-mcp
claude plugin install lenz@lenz
```

The first time Lenz is used, Claude Code asks you to sign in to your Lenz account (or run `/mcp`). No API key is needed. Free accounts include monthly credits.

Then ask in plain language, for example: "Check the claims in this draft with Lenz."

More: [lenz.io/integrations/mcp-server](https://lenz.io/integrations/mcp-server) · [Privacy](https://lenz.io/privacy) · [Terms](https://lenz.io/terms)
