---
name: doubaninfo-api
description: Fetch movie and TV metadata from the DoubanInfo API using a Douban ID, IMDb ID, title, or source URL. Use when Codex needs to query doubaninfo.com for structured JSON metadata, BBCode/PTGen-style formatted text, source mapping between Douban and IMDb, or usage/rate-limit details for scraper, bot, forum, PT, or media-library workflows.
---

# DoubanInfo API

## Overview

Use this skill to call the DoubanInfo API correctly and turn its responses into reliable outputs for scripts, bots, PT posting flows, and metadata ingestion.

Read `references/api_docs.md` before writing non-trivial integrations, especially when the task depends on response fields, search behavior, rate limits, or source forcing.

## Workflow

1. Determine the user's target input.
   Accept a Douban subject ID, IMDb ID, title, or a full source URL.

2. Choose the output mode.
   Use JSON by default for automation, parsing, storage, and downstream transformations.
   Use `format` when the user explicitly wants BBCode or PT-ready formatted text.

3. Build the request.
   Send a GET request to `https://doubaninfo.com/api/v1_douban.php`.
   Always include `key` and `url`.
   Add `douban=1` when the input is IMDb-centric but the user wants Douban data.
   Add `imdb=1` when the input is Douban-centric but the user wants IMDb-native data.
   Add `nocache=1` only when the user explicitly asks for fresh upstream data and the key tier allows it.

4. Execute safely.
   Keep the API key out of logs, commits, screenshots, and examples.
   Prefer environment variables or existing secret storage over hardcoding.

5. Interpret the response shape.
   If `format` is present, expect preformatted text content for direct posting.
   Otherwise expect JSON.
   For title-based searches without `format`, the API may return multiple matches; detect that and let the user choose or apply a clear rule.

6. Handle failures.
   Treat `400` as a request bug.
   Treat `403` as invalid key, exhausted quota, or account restriction.
   Treat `429` as temporary throttling; retry with backoff.
   Treat `500` and `502` as upstream/source instability; retry later and surface the raw item that failed.

## Request Rules

- Prefer `url` over legacy `sid`.
- For title searches, append the year when known to improve match precision.
- For PT/NexusPHP-style posting flows, request `format` and pass the returned text through with minimal rewriting.
- For media-library or bot integrations, request JSON and normalize only the fields the downstream system actually needs.
- Preserve both Douban and IMDb identifiers when available so later sync or enrichment steps stay cheap.

## Response Handling

- Check `success` first when consuming JSON.
- Use `site` to confirm whether the payload is Douban- or IMDb-oriented.
- Use `usage.limits` and `usage.used` to expose quota state in tooling or logs when helpful.
- Expect some optional fields to be empty strings or empty arrays when the upstream source lacks data.
- Treat arrays such as `genre`, `cast`, `director`, `writer`, `aka`, `awards`, and `full_celebrities` as the authoritative structured form instead of reparsing display text.

## Guardrails

- Do not invent undocumented parameters.
- Do not assume a title search returns exactly one result.
- Do not log or echo a real API key unless the user explicitly asks and understands the risk.
- If the user wants code, tailor the example to their stack and keep secrets parameterized.

## Developer Prompting

When the user wants integration code, read `references/developer_prompts.md` and reuse the closest prompt template instead of freehanding the request from scratch.

Prefer templates that ask for:
- environment-variable based secret handling
- request timeout and retry behavior
- explicit handling for `400`, `403`, `429`, `500`, and `502`
- clear branching between JSON mode and `format` mode
- a small wrapper function or class that can be reused in the user's codebase

## References

- Read `references/api_docs.md` for the current endpoint, parameters, status codes, examples, and important response fields.
- Read `references/developer_prompts.md` when generating Python, PHP, or Node integration code.
