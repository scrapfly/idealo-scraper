<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-idealo"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Idealo Scraper for Python. Product search and price history." width="100%">
  </picture></a>
</p>

# Idealo Scraper for Python

Search for a model with `scrape_search`. Use its ID with `scrape_price_history` to compare past prices.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-idealo) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/idealo-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [idealo.py](idealo.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_manufacturer` | `url` | None |
| `scrape_price_history` | `id`, `period` | `site_id` |
| `scrape_products` | `urls` | None |
| `scrape_search` | `query` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"query": "QUERY", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "product_id": {"type": ["string", "null"]},
      "name": {"type": ["string", "null"]},
      "url": {"type": ["string", "null"]},
      "image": {"type": ["string", "null"]},
      "price": {"type": ["number", "null"]},
      "currency": {"type": ["string", "null"]},
      "offer_count": {"type": ["integer", "null"]},
      "shop_name": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_manufacturer</code> · name, description, url, result_count</summary>

```json
{
  "type": "object",
  "properties": {
    "name": {"type": ["string", "null"]},
    "description": {"type": ["string", "null"]},
    "url": {"type": "string"},
    "result_count": {"type": ["integer", "null"]},
    "products": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "product_id": {"type": ["string", "null"]},
          "name": {"type": ["string", "null"]},
          "url": {"type": ["string", "null"]},
          "image": {"type": ["string", "null"]},
          "price": {"type": ["number", "null"]},
          "currency": {"type": ["string", "null"]},
          "offer_count": {"type": ["integer", "null"]},
          "shop_name": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_price_history</code> · product_id, period, currency, start_date</summary>

```json
{
  "type": "object",
  "properties": {
    "product_id": {"type": "string"},
    "period": {"type": "string"},
    "currency": {"type": "string"},
    "start_date": {"type": ["string", "null"]},
    "avg_price": {"type": ["number", "null"]},
    "lowest_price": {"type": ["number", "null"]},
    "lowest_price_days": {"type": ["integer", "null"]},
    "highest_price": {"type": ["number", "null"]},
    "highest_price_days": {"type": ["integer", "null"]},
    "points": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "date": {"type": ["string", "null"]},
          "price": {"type": ["number", "null"]}
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_products</code> · product_id, name, brand, url</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "product_id": {"type": ["string", "null"]},
      "name": {"type": ["string", "null"]},
      "brand": {"type": ["string", "null"]},
      "url": {"type": "string"},
      "image": {"type": ["string", "null"]},
      "description": {"type": ["string", "null"]},
      "rating": {"type": ["number", "null"]},
      "rating_count": {"type": ["integer", "null"]},
      "low_price": {"type": ["number", "null"]},
      "high_price": {"type": ["number", "null"]},
      "currency": {"type": ["string", "null"]},
      "offer_count": {"type": ["integer", "null"]},
      "offers": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "shop_name": {"type": ["string", "null"]},
            "shop_url": {"type": ["string", "null"]},
            "shop_rating": {"type": ["string", "null"]},
            "shop_rating_count": {"type": ["integer", "null"]},
            "price": {"type": ["number", "null"]},
            "currency": {"type": ["string", "null"]},
            "delivery_info": {"type": ["string", "null"]},
            "merchant_name": {"type": ["string", "null"]},
            "url": {"type": ["string", "null"]}
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/idealo-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
