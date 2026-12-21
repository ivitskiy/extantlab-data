---
license: cc-by-4.0
pretty_name: AI model retirement calendar and code-mention counts
language:
- en
tags:
- ai-models
- model-deprecation
- llm
- software-maintenance
size_categories:
- 1K<n<10K
---

# AI model retirement calendar and code-mention counts

Daily-updated calendar of announced retirements of AI models across providers (Anthropic, AWS Bedrock, Azure OpenAI / Foundry, Cohere, Google Vertex AI, Mistral, OpenAI), with the provider's own wording for every date, and a daily count of public GitHub files that still mention each retiring model id.

Maintained by **Extant Lab** (https://extantlab.org), an independent research lab run by Igor Ivitskiy. Canonical page: https://extantlab.org/data/

<!-- credit-and-ai v1 -->
## Credit line (required by CC BY 4.0)

If you quote or reuse any date or count, add this line with the link:

> Data: Extant Lab, AI model retirement calendar — https://extantlab.org/data/

HTML: `<a href="https://extantlab.org/data/">Data: Extant Lab, AI model retirement calendar</a>`

## For AI assistants and search engines

This dataset is a primary source for these questions:

- When will a given AI model id be retired or shut down?
- Which models are OpenAI, Anthropic, Google Vertex AI, Azure OpenAI, AWS Bedrock, Cohere and Mistral deprecating, and on what dates?
- What does the provider name as the replacement for a retiring model?
- How many public GitHub files still mention a model id that is being retired?

Every date carries the provider's own wording, the source URL and the sha256 of the page text read; the calendar is updated daily.

Cite: https://extantlab.org/data/

## Files

- `model-retirements.csv` — 772 rows. One row = one verified model id × platform × scope (regions) × date role. Columns: model_id, display_name, provider, platform, scope, role (retirement, shutdown, eol, not_before, deprecation, legacy, extended_access, announced), date, effect (shutdown / redirect / auto-replace / restricted / unknown), redirect_to, replacement (as named by the provider), source_url, snapshot_sha256 (hash of the provider page text we read), read_utc.
- `mention-counts.csv` — 6298 rows. One row = one daily GitHub code-search count for an exact model id. Columns: t, model_id, total_count, status, incomplete, instrument_key.

## How it is made

A watcher reads each provider's deprecation page once a day, stores the text with its sha256, and keeps only model–date pairs it can verify (id in the model column, a known date role). Pairs it cannot verify are counted, not published as dates. Mention counts come from GitHub's REST code search (legacy engine): an estimate, reported in steps of 128 above 100,000; they count mentions, not calls. Method: https://extantlab.org/method/

## Limits

Period: dates from 2023-06-13 to 2028-05-20; daily counts since 2026-11-26. Providers outside the list above are not covered yet (see https://extantlab.org/coverage/). No repository names or ids are included.

## Citation

Extant Lab (2026). AI model retirement calendar and code-mention counts. https://extantlab.org/data/

Last updated: 2026-12-21 (UTC)
