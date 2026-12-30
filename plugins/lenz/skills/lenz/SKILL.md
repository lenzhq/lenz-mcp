---
name: lenz
description: >-
  Fact-check factual statements, citations, figures, and logic against independent web sources using the Lenz MCP
  server (the review_text / continue_review / get_review / check_statements / get_check / check_usage tools). Use this whenever
  the user wants to know whether something is actually true, asks you to verify or sanity-check a
  factual statement, wants a paragraph / article / blog post / document / URL
  checked for factual accuracy before publishing or relying on it, questions a
  statistic or a historical/scientific/medical claim, wants the unchecked items from an
  earlier Lenz review checked, or asks you to double-check
  your OWN previous answer for hallucinations — even if they never say the words
  "fact-check". Requires the Lenz MCP (https://lenz.io/mcp) connected (OAuth or a free API key).
---

# Lenz Fact-Check

Check factual statements, figures, and citations against **independent web sources** using Lenz's hosted
MCP tools. Lenz runs factual verification through a multi-model pipeline (Framing → Research → Panel Review → Conclusion)
and returns unified `findings[]` with bucketed confidence, sources, citation checks, and suggested edits on drafts. It checks statements
against the open web, independent of whatever context the model was given — so it
complements groundedness/faithfulness checkers, it does not replace them.

## Prerequisite: the Lenz MCP must be connected

This skill drives the **Lenz MCP server** (`https://lenz.io/mcp`) and its tools:
`review_text`, `continue_review`, `get_review`, `check_statements`, `get_check`, `check_usage`. If those
tools are not available, do **not** try to fact-check by other means — tell the
user to connect Lenz first (OAuth for clients that support it, or a free API key),
per https://github.com/lenzhq/lenz-mcp, then retry.

## Workflow

1. **Decide whether there is anything to check.** Lenz checks facts, citations, arithmetic, and internal logic, not judgments:
   skip opinions, predictions, recommendations, and subjective statements. If the input
   holds no checkable statement, say so plainly and stop. The exception is a request to continue
   an earlier Lenz review or check its status ("Finish the unchecked items in review abc123"):
   the statements are already in that review, so don't stop here. Call `continue_review` to check
   what is left, or `get_review` to see where it stands. Do NOT split, reword, or
   tidy a draft yourself: Lenz reads it and extracts the statements, and a rewritten statement
   (a resolved pronoun, a dropped "analysts say", an added figure) is no longer the
   statement the user made.

2. **Review drafts and URLs with `review_text`; finish an earlier review with `continue_review`; check single statements or lists with `check_statements`.**
   - For a **multi-sentence draft, paragraph, article, attached document text (up to 150,000 characters), previous assistant answer, or public URL** (web page up to 50,000 characters, PDF, YouTube, public Google Doc, direct `.png`/`.jpg`/`.webp` image, or `.mp3`/`.m4a`/`.wav`/`.ogg`/`.webm` audio), pass the whole text or URL in `review_text(text=...)` (if it returns `status: running`, call `get_review(review_id)`). It runs up to 50 checks across factual statements and inline citations in the text, plus checks on arithmetic and tables, internal logic, and cross-references, returning unified `findings[]` with suggested edits for flagged sentences. Use `review_text` for short arithmetic or internal logic checks too. Charts and figures are checked only when Lenz receives the original PDF or Word file: if `review_text` has a `file` input in your client (it does in ChatGPT), pass the attachment there and leave `text` empty. Extracted text and URLs, including PDF and image links, get no chart or figure checks. If you send a PDF or Word document as extracted text or a link, tell the user that Lenz reviewed only the text and did not check the charts or figures.
   - For **items an earlier review left unchecked or failed**, call `continue_review(review_id=...)` instead of resubmitting the document. It checks the remaining `unchecked[]` items, resumes any `pending_verifiers`, and retries failed items that were not charged. Pass `item_ids` to pick specific items, or `verifiers` (`fact`, `citation`, `math`, `visual`, `logic`, `reference`) to pick kinds of check, never both; `max_checks` (1 or more) caps the run. If it returns `status: running`, call `get_review(review_id, run_id)` until that run finishes. Don't call `continue_review` again to poll: once a run has finished, another call starts the next batch.
   - For **one standalone statement** (`statement=...`), **separate statements the user listed** (`statements=[...]`), or **statement-source citation pairs** (`items=[...]` with `verifier="citation"`), use `check_statements` (`verifier` can be `"fact"` or `"citation"` only).
   With `verifier="fact"` (the default), Lenz checks each statement with a multi-model panel and automatically researches independent sources when needed, returning `findings[]` with a unified `verdict` across all six verifiers (`Supported / Partly supported / Partly contradicted / Contradicted / Insufficient evidence / Not checked`), server-computed `triage` (`fix / review / ok / not_checked`), a bucketed `confidence` (`high / medium / low`, `null` on citations), reviewer `rationale`, `fact.sources` (shown as `Top X of Y sources` on the card), and `fact.url` linking to the full report when available. `Insufficient evidence` means either no public or supplied record supports the factual claim, or a cited source could not be located or does not mention the statement (`not_in_source`, `page_not_found`, `doi_not_found`, carried in `citation.reason` and explained in `rationale`): never call it `Contradicted` or an error. On citations, a missing quote (`quote_not_in_source`) maps to `Contradicted` and mismatched reference details (`metadata_mismatch`) map to `Partly contradicted`. When `check_statements` returns `status: submitted` with a `check_id` (while source research is still running), tell the user it is running and call `get_check(check_id)` until it is `completed`.

3. **Present the results.** Per finding: state the statement, the verdict, and the
   confidence in plain language. **Lead with the items that need attention (`triage: "fix"`, then `triage: "review"`)**:
   that is what the user needs. Show `rationale` as the reviewers' reasoning, list `fact.sources`
   (and `fact.url` when present), and offer `suggestion.rewrite` as a suggested edit for the user to review.
   If a review still has `unchecked[]` items, say how many: they were not checked, so never present them as clean.

## Guardrails

- **Directional, not absolute.** Confidence is bucketed (high / medium / low), not
  a calibrated probability. Never present a verdict as certain: surface the
  confidence and keep the caveat.
- **Pass the text in the user's own language.** Lenz reads the language of the answer from
  the text you send, so a German statement goes in as German words, not translated or
  paraphrased into English. Leave `language` unset; set it only when the user explicitly asks
  for the answer in another language (`en`, `de`, `es`, and the other supported codes), never to
  match the conversation or the locale.
- **Check allowance.** One pool of checks funds every tool: 1 check per factual statement, with no extra checks for deeper source research; 1 check per citation checked, and 0 when the source could not be read. Inside `review_text` and `continue_review`, `math`, `visual`, `logic`, and `reference` checks cost 0 when clean and 1 for each issue found; a clean `review_text` review where these ran and nothing else was charged costs 1 check in total. Cache hits, `get_review`, `get_check`, and `check_usage` cost 0.
  Start with `review_text` on drafts/URLs or `check_statements` on individual statements, and use `continue_review` to finish an earlier review. `check_usage` returns `plan`, `credits_remaining` (the remaining balance in checks), `costs`, and `resets_at`; it is never a prerequisite for a check.
- **When a call comes back `quota_exhausted`, stop and say so.** The check balance is
  spent — retrying, rephrasing the statement, or falling back to another Lenz tool
  will not work, and silently dropping the check leaves the user believing the
  statement was verified. Tell them plainly that the check did not run, why, and
  give them the `manage_url` from the result, when there is one, so they can add checks or update their plan.
- **`rate_limited` is different — that one does clear.** Report the
  `retry_after_seconds` from the result rather than saying "try again shortly".
- **Say when nothing is checkable.** If the input is all opinion / prediction /
  subjective, tell the user there is no factual statement to verify rather than forcing
  a verdict.
- **Multiple statements:** give a per-statement finding from the `findings` rows Lenz returns; don't
  collapse a mixed set into one blanket answer.

## Example

> **User:** Double-check this before I publish: "90% of startups fail within their
> first year."
>
> → `check_statements(statement="90% of startups fail within their first year.")`
> → `verdict: "Contradicted"` (high confidence), with the reviewers' reasoning, `fact.sources`, and `fact.url`.
>
> **You:** That comes back **Contradicted** (high confidence): most new businesses survive their
> first year, and official figures (such as BLS Business Employment Dynamics) put first-year
> closures at about one in five.
