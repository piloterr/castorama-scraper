<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=castorama-scraper"><img src="images/banner.png" alt="Castorama Scraper API by Piloterr – scrape Castorama data as JSON" width="100%"></a>
</p>

# Castorama Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=castorama-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Castorama Scraper API** lets you extract public data from Castorama as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Castorama Product API** — Get a Castorama product from its URL: EAN, brand, price, previous price, stock, rating, images and specifications, to follow offers.
- **Castorama Search API** — Search Castorama by keyword or listing URL and get DIY products with EAN, price, unit price, rating and page totals.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Castorama Product API](#castorama-product-api) | `/v2/castorama/product` | 100 | Get a Castorama product from its URL |
| [Castorama Search API](#castorama-search-api) | `/v2/castorama/search` | 100 | Search Castorama by keyword or listing URL and get DIY products with EAN, price, unit price, rating and page totals. |

## Table of contents

- [How it works](#how-it-works)
- [Castorama Product API](#castorama-product-api)
- [Castorama Search API](#castorama-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=castorama-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Castorama Product API

Get a Castorama product from its URL: EAN, brand, price, previous price, stock, rating, images and specifications, to follow offers.

`GET | POST https://api.piloterr.com/v2/castorama/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of a product page on www.castorama.fr ending in .prd. A keyword, a search URL or a category URL returns 400. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/castorama/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.castorama.fr/mastic-bain-et-cuisine-blanc-rubson-280-ml/5410091628840_CAFR.prd",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type CastoramaProduct = {
  ean?: string;
  url?: string;
  name?: string;
  brand?: string;
  price?: number;
  images?: string[];
  rating?: number;
  currency?: string;
  in_stock?: boolean;
  was_price?: number;
  description?: string;
  review_count?: number;
  price_display?: string;
  specifications?: {
    name?: string;
    value?: string;
  }[];
  was_price_display?: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.castorama.fr/mastic-bain-et-cuisine-blanc-rubson-280-ml/5410091628840_CAFR.prd",
});

const response = await fetch(`https://api.piloterr.com/v2/castorama/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as CastoramaProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/castorama/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.castorama.fr/mastic-bain-et-cuisine-blanc-rubson-280-ml/5410091628840_CAFR.prd"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "ean": "5410091628840",
  "url": "https://www.castorama.fr/mastic-bain-et-cuisine-blanc-rubson-280-ml/5410091628840_CAFR.prd",
  "name": "Mastic bain et cuisine blanc, Rubson 280 ml",
  "brand": "Rubson",
  "price": 10.9,
  "images": [
    "https://media.castorama.fr/is/image/Castorama/mastic-bain-et-cuisine-blanc-rubson-280-ml~5410091628840_30c_FR_CF",
    "https://media.castorama.fr/is/image/Castorama/mastic-bain-et-cuisine-blanc-rubson-280-ml~5410091628840_30t_FR_CF"
  ],
  "rating": 4.5,
  "currency": "EUR",
  "in_stock": true,
  "was_price": null,
  "description": "Le mastic sanitaire Rubson blanc de 280 ml garantit une étanchéité parfaite et durable pour vos baignoires, éviers et douches. Conçu spéc…",
  "review_count": 55,
  "price_display": "10,90 €",
  "specifications": [
    {
      "name": "Type d'article",
      "value": "Mastic cuisine et salle de bains"
    },
    {
      "name": "Marque",
      "value": "Rubson"
    }
  ],
  "was_price_display": null
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `ean` | string | EAN barcode of the product. |
| `url` | string | URL of the product page. |
| `name` | string | Product title. |
| `brand` | string | Brand listed in the specifications. |
| `price` | number | Current price. |
| `images` | string[] | Product image URLs. |
| `rating` | number | Average customer rating out of 5. |
| `currency` | string | Currency code of the price. |
| `in_stock` | boolean | Whether the page declares the product in stock. |
| `was_price` | number | Previous crossed-out price, or null. |
| `description` | string | Product description. |
| `review_count` | integer | Number of customer reviews. |
| `price_display` | string | Current price in French format. |
| `specifications[]` | object[] | Technical characteristics, each with name and value. |
| `specifications[].name` | string |  |
| `specifications[].value` | string |  |
| `was_price_display` | null | Previous price in French format, or null. |

## Castorama Search API

Search Castorama by keyword or listing URL and get DIY products with EAN, price, unit price, rating and page totals.

`GET | POST https://api.piloterr.com/v2/castorama/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword, or a castorama.fr URL of a /search page or a .cat category page. |
| `page` | number | — | Page of results, starting at 1. It replaces any page number written in the URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/castorama/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "joint silicone",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type CastoramaSearch = {
  results?: {
    ean?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    rating?: number;
    currency?: string;
    position?: number;
    was_price?: unknown;
    unit_price?: number;
    review_count?: number;
    price_display?: string;
    was_price_display?: unknown;
    unit_price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "joint silicone",
});

const response = await fetch(`https://api.piloterr.com/v2/castorama/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as CastoramaSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/castorama/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "joint silicone"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "ean": "5410091628840",
      "url": "https://www.castorama.fr/mastic-bain-et-cuisine-blanc-rubson-280-ml/5410091628840_CAFR.prd",
      "name": "Mastic bain et cuisine blanc, Rubson 280 ml",
      "image": "https://media.castorama.fr/is/image/Castorama/mastic-bain-et-cuisine-blanc-rubson-280-ml~5410091628840_30c_FR_CF",
      "price": 10.9,
      "rating": 4.5,
      "currency": "EUR",
      "position": 1,
      "was_price": null,
      "unit_price": 38.93,
      "review_count": 55,
      "price_display": "10,90 €",
      "was_price_display": null,
      "unit_price_display": "38,93 € / L"
    },
    {
      "ean": "3178040407893",
      "url": "https://www.castorama.fr/mastic-rubson-sanitaire-salle-de-bains-saine-mastic-blanc-cartouche-280ml/3178040407893_CAFR.prd",
      "name": "Mastic Rubson Sanitaire Salle de bains Saine Mastic blanc cartouche 280ml",
      "image": "https://media.castorama.fr/is/image/Castorama/mastic-rubson-sanitaire-salle-de-bains-saine-mastic-blanc-cartouche-280ml~3178040407893_10c…",
      "price": 12.9,
      "rating": 4.33,
      "currency": "EUR",
      "position": 2,
      "was_price": null,
      "unit_price": null,
      "review_count": 6,
      "price_display": "12,90 €",
      "was_price_display": null,
      "unit_price_display": null
    }
  ],
  "pagination": {
    "next": "https://www.castorama.fr/search?term=joint+silicone&page=2",
    "page": 1,
    "per_page": 53,
    "total_pages": 188,
    "total_results": 8998
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Products of the page: position, ean, name, url, image, price, was_price, currency, unit price, rating, review_count. |
| `results[].ean` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].rating` | number |  |
| `results[].currency` | string |  |
| `results[].position` | integer |  |
| `results[].was_price` | null |  |
| `results[].unit_price` | number |  |
| `results[].review_count` | integer |  |
| `results[].price_display` | string |  |
| `results[].was_price_display` | null |  |
| `results[].unit_price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next page URL. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Castorama plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=castorama-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Castorama?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/castorama/product` **100**, `/v2/castorama/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=castorama-scraper) for plans.

### What data does the Castorama API return?

Each endpoint returns structured JSON: **Castorama Product** — `ean`, `url`, `name`, `brand`, `price`, `images`; **Castorama Search** — `results[]`, `results[].ean`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

### How do I paginate Castorama results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=castorama-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=castorama-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=castorama-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=castorama-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Castorama is a trademark of its respective owner. This repository is not affiliated with or endorsed by Castorama. Examples are released under the MIT license.</sub>
