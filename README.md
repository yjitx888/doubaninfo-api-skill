# DoubanInfo API Codex Skill

Codex skill for integrating with the DoubanInfo API.

This repository packages a reusable Codex skill that helps generate safer Python, PHP, and Node.js integration code for the DoubanInfo movie and TV metadata API.

## Why this exists

The DoubanInfo API supports:

- Douban ID lookups
- IMDb ID lookups
- title-based search
- source URL lookups
- structured JSON metadata
- BBCode / PT-ready formatted output
- source switching between Douban and IMDb

This skill teaches Codex when to use the API, which parameters are valid, how the response modes differ, and how to generate more production-friendly client code.

## Features

- installable local Codex skill
- packaged API reference for DoubanInfo
- developer prompt templates for Python, PHP, and Node.js
- safer defaults around secrets, retries, and timeouts
- support for JSON mode and `format` mode

## Repository layout

```text
.
|-- README.md
`-- doubaninfo-api/
    |-- SKILL.md
    |-- agents/
    |   `-- openai.yaml
    `-- references/
        |-- api_docs.md
        `-- developer_prompts.md
```

## Installation

Copy the `doubaninfo-api` folder into your local Codex skills directory.

### Windows

```powershell
Copy-Item -Recurse -Force .\doubaninfo-api "$HOME\.codex\skills\doubaninfo-api"
```

### macOS / Linux

```bash
mkdir -p ~/.codex/skills
cp -R ./doubaninfo-api ~/.codex/skills/doubaninfo-api
```

Restart Codex if needed.

## Usage

Invoke the skill explicitly in your prompt:

```text
Use $doubaninfo-api to generate Python integration code for the DoubanInfo API.
```

### Example prompts

```text
Use $doubaninfo-api to write a reusable Python client for the DoubanInfo API with retry, timeout, and JSON/BBCode modes.
```

```text
Use $doubaninfo-api to generate a PHP 8.1 DoubanInfoClient for my PT site backend.
```

```text
Use $doubaninfo-api to write a Node.js fetch-based client that supports JSON mode and format mode.
```

## What the skill teaches Codex

- when to use the DoubanInfo API
- how to build requests correctly
- when to prefer `url` over `sid`
- how `format` changes the response shape
- how to handle `400`, `403`, `429`, `500`, and `502`
- how to keep API keys out of source control

## Official API docs

- [DoubanInfo API usage page](https://doubaninfo.com/api/api_usage.php)

## Security notes

- Never commit a real API key.
- Prefer environment variables such as `DOUBANINFO_API_KEY`.
- Review generated code before deploying it in production.

## Publishing note

This repository distributes a Codex skill, not the API service itself. Users still need their own valid DoubanInfo API key to make requests.
