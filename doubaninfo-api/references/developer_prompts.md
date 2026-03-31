# Developer Prompt Templates

Use these templates when the user wants implementation help rather than only documentation.

## General template

```text
Use $doubaninfo-api to generate production-friendly {language} integration code for the DoubanInfo API.

Requirements:
- Use `https://doubaninfo.com/api/v1_douban.php`
- Read the API key from an environment variable, not a hardcoded string
- Accept `url` as Douban ID, IMDb ID, title, or full source URL
- Support JSON mode by default
- Support optional BBCode mode through the `format` parameter
- Handle 400, 403, 429, 500, and 502 explicitly
- Add a timeout
- Add retry/backoff for 429 and transient 5xx failures
- Return structured data in JSON mode and raw text in format mode
- Keep the example easy to drop into an existing project

Also include:
- one usage example
- one note about title-plus-year matching
- one note about not logging the real API key
```

## Python template

```text
Use $doubaninfo-api to write Python integration code for the DoubanInfo API.

Target:
- Python 3.10+
- `requests` library
- one reusable function named `fetch_doubaninfo`

Requirements:
- Load the key from `DOUBANINFO_API_KEY`
- Parameters: `query`, `format_mode=False`, `force_site=None`, `nocache=False`, `timeout=30`
- Map `force_site="douban"` to `douban=1`
- Map `force_site="imdb"` to `imdb=1`
- In JSON mode, call `response.json()` and validate the `success` field when present
- In format mode, return `response.text`
- Retry 429, 500, and 502 with exponential backoff
- Raise clear exceptions for 400 and 403

Output:
- complete code
- short example usage
- short explanation of how to switch between JSON and BBCode mode
```

## PHP template

```text
Use $doubaninfo-api to write PHP integration code for the DoubanInfo API.

Target:
- PHP 8.1+
- cURL-based implementation
- one reusable class named `DoubanInfoClient`

Requirements:
- Read the key from `$_ENV['DOUBANINFO_API_KEY']`
- Provide a method that accepts `query`, `formatMode`, `forceSite`, and `nocache`
- Build the query string safely
- Set connect and total timeout values
- Retry 429, 500, and 502
- Throw meaningful exceptions for 400 and 403
- Return decoded arrays for JSON mode and raw string for format mode

Output:
- complete class
- one usage example
- one note on plugging it into an existing PT or CMS backend
```

## Node template

```text
Use $doubaninfo-api to write Node.js integration code for the DoubanInfo API.

Target:
- Node.js 20+
- native `fetch`
- one reusable async function named `fetchDoubanInfo`

Requirements:
- Read the key from `process.env.DOUBANINFO_API_KEY`
- Accept `query`, `formatMode = false`, `forceSite = null`, `nocache = false`, `timeoutMs = 30000`
- Use `AbortController` for timeout handling
- Retry 429, 500, and 502 with backoff
- Throw explicit errors for 400 and 403
- Return parsed JSON in default mode and raw text in format mode

Output:
- complete code
- one usage example
- one short section showing how to request BBCode output
```

## Plugin or bot template

```text
Use $doubaninfo-api to generate integration code for a {bot/plugin/framework} that calls the DoubanInfo API.

Requirements:
- hide the API key in environment or config
- support both structured JSON mode and optional format mode
- normalize the fields actually needed by the target app
- handle throttling and transient failures
- avoid assuming title search always returns exactly one match

Include:
- adapter code
- a small usage example
- notes on where to plug it into the target app
```
