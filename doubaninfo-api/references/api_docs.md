# DoubanInfo API Reference

Source page: https://doubaninfo.com/api/api_usage.php
Primary endpoint: `https://doubaninfo.com/api/v1_douban.php`
Method: `GET`

## Core behavior

- Authenticate with `key`.
- Pass the lookup value in `url`.
- `url` can be a Douban ID, a Douban link, an IMDb ID, a title, or a title plus year.
- JSON is the default response mode.
- Add `format` to request BBCode/PT-ready formatted text.
- If a title search matches multiple items:
  - With `format`, the service auto-selects the newest matching title for formatted output.
  - Without `format`, the service may return a list of matches for the client to choose from.

## Parameters

### Required

- `key`: API key from the DoubanInfo user dashboard.
- `url`: Douban ID, IMDb ID, title, or source URL.

### Optional

- `format`: Use `bbcode` or simply append `&format` to receive formatted plain text suitable for PT posts.
- `sid`: Legacy alias for `url`. Prefer `url`.
- `douban=1`: Force Douban-oriented data when the input is IMDb-based.
- `imdb=1`: Force IMDb-oriented data when the input is Douban-based.
- `nocache=1`: Bypass cache for VIP/SVIP or limited special keys.

## Recommended request patterns

### JSON metadata

```text
https://doubaninfo.com/api/v1_douban.php?url=30433456&key=YOUR_API_KEY
```

### BBCode/PT-ready output

```text
https://doubaninfo.com/api/v1_douban.php?url=30433456&key=YOUR_API_KEY&format
```

### cURL

```bash
curl -G "https://doubaninfo.com/api/v1_douban.php" \
  --data-urlencode "url=tt9603208" \
  --data-urlencode "key=$DOUBANINFO_API_KEY"
```

### Python

```python
import os
import requests

resp = requests.get(
    "https://doubaninfo.com/api/v1_douban.php",
    params={
        "url": "30433456",
        "key": os.environ["DOUBANINFO_API_KEY"],
    },
    timeout=30,
)
resp.raise_for_status()
data = resp.json()
```

## Status codes

- `200`: Success.
- `400`: Missing or invalid request parameters.
- `403`: Invalid key, exhausted quota, or banned account.
- `429`: Too many requests or queue saturation. Retry after a short delay with backoff.
- `500` or `502`: Upstream Douban/IMDb instability or anti-bot blocking. Retry later.

## Important JSON fields

### Common system fields

- `success`: Boolean success flag.
- `site`: `douban` or `imdb`.
- `sid`: Internal session or item identifier.
- `format`: Present when formatted text output is requested.
- `tier`: Key tier such as `svip`.
- `usage`: Object with `limits` and `used` counters for per-minute and per-day quotas.

### Common content fields

- `title`
- `year`
- `summary`
- `poster` or `cover`
- `genre`
- `region`
- `language`
- `release_date`
- `duration` or `runtime`
- `aka`
- `director`
- `writer`
- `cast`
- `imdb_id`
- `imdb_rating`
- `imdb_votes`

### Douban-heavy fields

- `chinese_title`
- `douban_rating`
- `douban_votes`
- `full_celebrities`
- `awards`

### IMDb-heavy fields

- `original_title`
- `content_rating`
- richer structured arrays such as `release`, `certificates`, `directors`, and `writers` may appear in IMDb-oriented responses.

## Integration guidance

- Use title plus year for the best search precision.
- Use JSON for bots, databases, plugins, and media-library ingestion.
- Use `format` for PT/NexusPHP posting workflows.
- Surface `usage` in tooling if you need live quota awareness.
- Keep real keys in environment variables, config files outside source control, or secret managers.
