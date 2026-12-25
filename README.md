<p align="center">
  <img src="assets/logo.png" alt="Lenz" width="96" height="96">
</p>

<h1 align="center">Lenz Fact-Check</h1>

<p align="center">
  Connect Lenz to any MCP client: check the facts, figures, and citations in your work against primary and authoritative sources.
</p>

<p align="center">
  <a href="https://lenz.io">Website</a> ·
  <a href="https://lenz.io/api-credentials">Get an API key</a> ·
  <a href="https://lenz.io/developers">Developer docs</a>
</p>

<p align="center">
  <a href="https://chatgpt.com/plugins/plugin_asdk_app_6ad9d66b35dc8191b2dfaa59f7b1cfa9"><img src="https://img.shields.io/badge/Install_in_ChatGPT-10A37F?style=for-the-badge&logo=openai&logoColor=white" alt="Install Lenz in ChatGPT" height="28"></a>
  &nbsp;
  <a href="https://claude.ai/directory/connectors/lenz"><img src="https://img.shields.io/badge/Add_to_Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Add Lenz to Claude" height="28"></a>
  &nbsp;
  <a href="https://cursor.com/en/install-mcp?name=lenz&config=eyJ1cmwiOiJodHRwczovL2xlbnouaW8vbWNwIn0%3D"><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add Lenz to Cursor" height="28"></a>
  &nbsp;
  <a href="https://vscode.dev/redirect/mcp/install?name=lenz&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Flenz.io%2Fmcp%22%7D"><img src="https://img.shields.io/badge/Install_in_VS_Code-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Install Lenz in VS Code" height="28"></a>
</p>

<p align="center"><sub>One-click install (OAuth — no API key needed).</sub></p>

---

[Lenz](https://lenz.io) checks the facts, figures, and citations in your work so you can sign off or publish with confidence. It verifies factual statements against primary and authoritative sources (Framing → Research → Panel Review → Conclusion) and checks that the references a draft cites exist and support what's written. Lenz runs an official
**remote MCP server** at `https://lenz.io/mcp`: a hosted [Model Context Protocol](https://modelcontextprotocol.io)
endpoint that exposes Lenz's document review and statement verification as tools your AI assistant can call.

**What this repo holds:** the setup instructions below, the registry entry (`server.json`) and the
Claude Code plugin (`plugins/lenz/`). Lenz hosts and runs the server itself; its code is not in this
repo, and there is nothing to install or run.

It verifies claims **against the open web**, independent of whatever context your model
was given — so it complements retrieval/groundedness checkers rather than replacing them.

- **Hosted, no install:** point your client at `https://lenz.io/mcp`. Nothing to run locally.
- **Auth:** **OAuth** (no key — for clients that support it) or a free Lenz **API key** (`Authorization: Bearer lenz_…`).
- **Transport:** Streamable HTTP, stateless. Supports the 2025-11-25 and 2026-07-28 protocol revisions.

## Tools

| Tool | What it does |
|------|--------------|
| **`review_text`** | The default first step for a whole draft, paragraph, article, attached document text, previous assistant answer or public URL (web page, PDF, YouTube video, public Google Doc, direct `.png`/`.jpg`/`.webp` image link, or direct `.mp3`/`.m4a`/`.wav`/`.ogg`/`.webm` audio link; text up to 150,000 characters, URL pages read up to 50,000). Lenz runs up to 50 checks across factual statements and inline citations in one pass (`max_checks=50`, `suggest_edits=true`), checks arithmetic and tables, internal logic, and cross-references (plus charts and figures, but only when the original PDF or Word file is passed via `file`, e.g. in ChatGPT, not as extracted text or a URL in `text`), returns unified `findings[]` with suggested inline edits (`suggestion.edits` / `suggested_edits`) for flagged passages, and stores the review in the account (`private` by default, or `unlisted` with a shareable `report_url`). If the review is still running after the client's tool-call wait, it returns `status: running` with a `review_id`, and `get_review` waits for the rest. To check anything left in `unchecked[]`, call `continue_review`. |
| **`continue_review`** | Continue a finished review by `review_id` without resubmitting the document. It checks the remaining `unchecked[]` items, resumes any `pending_verifiers`, and retries failed items that were not charged. Narrow the run with `item_ids` (specific items) or `verifiers` (`fact`, `citation`, `math`, `visual`, `logic`, `reference`), but not both; cap it with `max_checks` (1 or more). If the run is still going, it returns `status: running` with a `review_id` and `run_id` to pass to `get_review`. |
| **`get_review`** | Wait for a running `review_text` or `continue_review` by `review_id`, or fetch a finished review's `findings[]`. Pass the optional `run_id` to wait for or fetch a specific continuation run. Read-only; uses 0 checks. |
| **`check_statements`** | Check one standalone statement (`statement`), up to 20 separate statements (`statements`), or 1 to 20 statement-source citation pairs (`items` with `verifier="citation"`). Supports `verifier="fact"` (default) and `verifier="citation"`. Send short arithmetic or internal logic checks to `review_text`, and unchecked or failed items from an earlier review to `continue_review`. For `verifier="fact"` (1 check per statement), Lenz checks each statement with a multi-model panel and automatically researches independent sources when needed, returning `findings[]` with `verdict`, bucketed `confidence`, reviewer `rationale`, `fact.sources`, `fact.url`, and `suggestion.rewrite` (or `status: submitted` with `check_id` when source research is still running). |
| **`get_check`** | Wait for a running `check_statements` by `check_id`, or fetch a finished statement or citation check. Read-only; uses 0 checks. |
| **`check_usage`** | Remaining checks (`credits_remaining`), the per-capability price list (`costs`), renewal date (`resets_at`), and current plan. Never a prerequisite for a check. |

**Language.** Lenz answers in the language of the text it is given, so pass the text or statement in the user's own words and language, not translated. The `language` argument is for a user who explicitly asks for the answer in another language; choose a supported code from the tool's language enum; leave it unset otherwise. When it is unset, the connector sends `language: "auto"` and the API picks the language from the text, falling back to English when automatic selection is declined.

**Prompts.** Clients that surface MCP prompts get two: **Check this text with Lenz** and **Check your last answer with Lenz**. Each takes the text to check and starts a review or statement check. Lenz cannot see the conversation, so **Check your last answer** needs the answer pasted in.

> Verdicts are **directional, not absolute**: confidence is returned as bucketed
> language with a caveat, not a calibrated probability.

## The result card

In the **ChatGPT app** and **Claude**, a check comes back as a card in the conversation as
well as text. From the card you can expand details (`Details`), view consulted sources (`Top sources (N)`), or open the full report (`Open full report →`). Every other client gets the same results as text; nothing depends on the card.

## Quickstart

Two ways to connect, depending on your client:

- **OAuth** — for clients that support it (e.g. the ChatGPT plugin and Claude connectors). No key to
  paste; you sign in to Lenz and authorize the connection.
- **API key** — works with any MCP client via an `Authorization` header.

### Connect with OAuth (no API key)

**ChatGPT (web, desktop and mobile):** Lenz is in the ChatGPT plugin directory.
Open the [Lenz plugin page](https://chatgpt.com/plugins/plugin_asdk_app_6ad9d66b35dc8191b2dfaa59f7b1cfa9)
(or in the app, **Settings → Integrations → Plugins**), click **Install plugin**,
then **Continue to Lenz**, and approve two screens: **Connect and return to
ChatGPT**, then **Allow access**. In a Business, Enterprise or Edu workspace, an admin
can enable or pre-install Lenz in **Admin Console → Plugins**. One sign-in
covers web, desktop and mobile.

**Claude (web, desktop and mobile):** Lenz is an official Claude connector.
Open the [Lenz connector page](https://claude.ai/directory/connectors/lenz) and
click **Connect to Claude** (for a team: **Connect to your team**), or in the app:
**Settings → Customize**, open Lenz (search at the top if it isn't listed) and
click **Connect**. In the browser, approve two screens: **Connect and return to
Claude**, then **Allow access**. One account covers web, desktop and mobile.

If Claude then says "You started connecting to Lenz but didn't finish", your
browser is likely signed in to another Claude account. Sign it in to the same
account as the app and connect again.

For any other client that supports OAuth for MCP, add the server with just its URL
and no headers:

```json
{
  "mcpServers": {
    "lenz": {
      "type": "http",
      "url": "https://lenz.io/mcp"
    }
  }
}
```

The first time you use it, your client walks you through a one-time sign-in: you
authenticate on Lenz's own screen and authorize the connection — no key is stored in your
config. Your assistant then checks statements and citations on your behalf against your Lenz account's checks.
You can revoke the connection at any time; see the [privacy policy](https://lenz.io/privacy).

### Connect with an API key

**1. Get a free API key** at [lenz.io/api-credentials](https://lenz.io/api-credentials)
(format `lenz_…`).

**2. Add the server** to your client (examples below). Authenticate with
`Authorization: Bearer <your-key>`.

### Claude Code

As a plugin (the connector plus the [`lenz-fact-check`](plugins/lenz/skills/lenz-fact-check) skill;
sign in with `/mcp` on first use):

```bash
claude plugin marketplace add lenzhq/lenz-mcp
claude plugin install lenz@lenz
```

Or the connector alone, with an API key:

```bash
claude mcp add --scope user --transport http lenz https://lenz.io/mcp \
  --header "Authorization: Bearer ${LENZ_API_KEY}"
```

`--scope user` makes Lenz available in every project; without it, Claude Code adds the
server only to the directory you run the command in.

### Cursor

**One click:** use the [**Add Lenz to Cursor**](https://cursor.com/en/install-mcp?name=lenz&config=eyJ1cmwiOiJodHRwczovL2xlbnouaW8vbWNwIn0%3D)
button above — it adds the server and signs you in via OAuth (no key to paste).

With an API key instead (CI, a shared config): export `LENZ_API_KEY=lenz_…` and add this to
`~/.cursor/mcp.json`. Cursor reads environment variables only as `${env:NAME}`.

```json
{
  "mcpServers": {
    "lenz": {
      "url": "https://lenz.io/mcp",
      "headers": { "Authorization": "Bearer ${env:LENZ_API_KEY}" }
    }
  }
}
```

### VS Code

**One click:** use the [**Install in VS Code**](https://vscode.dev/redirect/mcp/install?name=lenz&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Flenz.io%2Fmcp%22%7D)
button above (OAuth, no key), or add it from a terminal; VS Code asks you to sign in on first
connection:

```bash
code --add-mcp '{"name":"lenz","type":"http","url":"https://lenz.io/mcp"}'
```

With an API key instead: run **MCP: Open User Configuration** in VS Code and add
`"headers": { "Authorization": "Bearer lenz_…" }` to the `lenz` entry.

### Codex

```bash
codex mcp add lenz --url https://lenz.io/mcp
```

This registers the server in `~/.codex/config.toml` and opens the Lenz sign-in. If the sign-in
is interrupted, run `codex mcp login lenz`. With an API key instead, add
`--bearer-token-env-var LENZ_API_KEY` and export `LENZ_API_KEY=lenz_…` where Codex runs.

### Any other MCP client

Add this to your client's MCP config, with your key in place of `lenz_…`. A client that supports
MCP sign-in can leave out `headers` and sign in instead.

```json
{
  "mcpServers": {
    "lenz": {
      "type": "http",
      "url": "https://lenz.io/mcp",
      "headers": {
        "Authorization": "Bearer lenz_…"
      }
    }
  }
}
```

Claude Desktop and claude.ai connect through **Settings → Customize** (above), not through a
config file.

### MCP Inspector (try the tools by hand)

```bash
npx @modelcontextprotocol/inspector
# Transport: Streamable HTTP · URL: https://lenz.io/mcp
# Header: Authorization: Bearer <your-key>
```

## Example

> **You:** Check with Lenz whether indeed 90% of startups fail within their first year.
>
> The assistant calls `check_statements` and gets back *Inaccurate*, high confidence, with the
> reviewers' reasoning, the sources consulted (`fact.sources`), and a link to the full report
> (`fact.url`): most new businesses survive their first year, and official figures put
> first-year closures at about one in five.

## Checks

Every tool call that runs a check or review draws on **one pool of checks** on your Lenz account:

- **Fact check (`verifier="fact"` and fact rows in `review_text` and `continue_review`):** **1 check** per statement checked (deeper source research costs no extra checks).
- **Citation check (`verifier="citation"` and inline citations in `review_text` and `continue_review`):** **1 check** per citation checked (unreadable/unchecked sources and cached judgments cost **0 checks**).
- **Internal checks inside `review_text` and `continue_review` (`math`, `visual`, `logic`, `reference`):** **0 checks** when clean (clean checks pass silently); **1 check** for each issue found. The exception is a clean `review_text` review where internal checks ran and nothing else was charged: it costs **1 check** in total.
- **Read-only calls & cache hits:** `get_review`, `get_check`, `check_usage`, and cached verdicts cost **0 checks**. A repeated `review_text` or `check_statements` call inside the replay window is answered from the first call and charged once.

For backwards compatibility on the wire, JSON fields retain `credits` names: `check_usage` returns the check balance in `credits_remaining` alongside `costs` (the live per-capability price list — read weights from there rather than assuming them) and `resets_at`, and completed reviews and checks report `credits_charged`.

Free accounts include a monthly check allowance that renews each period, plus a one-time signup grant; top-ups add non-expiring checks on top, spent only after the monthly allowance is used. See plans at [lenz.io/plans](https://lenz.io/plans).

**When you run out**, tools return `status: "quota_exhausted"` with a `message` and,
except in ChatGPT, a `manage_url` pointing at the plans page. It is not retryable — the balance is spent
until you add checks or the monthly allowance renews. An agent should say so plainly rather
than retrying or quietly skipping the check.

`status: "rate_limited"` is a different thing: a rate limit, not a spent balance. That
one does clear on its own, and the result carries `retry_after_seconds` telling you when.

## Skills

Prefer a guided workflow to calling the tools yourself? The
[`lenz-fact-check`](plugins/lenz/skills/lenz-fact-check) skill turns "is this true?" into a
structured pass: it runs `review_text` on drafts/URLs or `check_statements` on individual claims,
picks up unchecked or failed items with `continue_review`, and reports verdicts with their confidence, reasoning, and sources (with the directional-not-absolute caveat built in). Point your agent at
[`plugins/lenz/skills/lenz-fact-check/SKILL.md`](plugins/lenz/skills/lenz-fact-check/SKILL.md).

## Links

- **Website:** [lenz.io](https://lenz.io)
- **Get a key:** [lenz.io/api-credentials](https://lenz.io/api-credentials)
- **Developer docs:** [lenz.io/developers](https://lenz.io/developers)
- **SDKs:** [Python](https://github.com/lenzhq/lenz-io-python) · [Node](https://github.com/lenzhq/lenz-io-node)

## Support

Questions or issues? [Open an issue](https://github.com/lenzhq/lenz-mcp/issues) or
[get in touch](https://lenz.io/contact). To report a security problem, see [SECURITY.md](SECURITY.md).

## License

[Apache-2.0](LICENSE) © Lenz IO. The Lenz name and logos (`assets/`) are
trademarks of Lenz IO and are not granted by the license — see [NOTICE](NOTICE).

## Maintainer

[@paveljor](https://github.com/paveljor)
