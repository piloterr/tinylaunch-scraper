<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="TinyLaunch Scraper API by Piloterr – scrape TinyLaunch data as JSON" width="100%"></a>
</p>

# TinyLaunch Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr TinyLaunch Scraper API** lets you extract public data from TinyLaunch as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **TinyLaunch Product API** — Fetch one TinyLaunch launch, including description, maker, website, screenshots, and comments.
- **TinyLaunch Search API** — List TinyLaunch launches for the current period, a past week, or a keyword.

Use it for startup discovery, competitor watch, lead generation, investment sourcing or market research on new products and tools.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [TinyLaunch Product API](#tinylaunch-product-api) | `/v2/tinylaunch/product` | 100 | Fetch one TinyLaunch launch, including description, maker, website, screenshots, and comments. |
| [TinyLaunch Search API](#tinylaunch-search-api) | `/v2/tinylaunch/search` | 100 | List TinyLaunch launches for the current period, a past week, or a keyword. |

## Table of contents

- [How it works](#how-it-works)
- [TinyLaunch Product API](#tinylaunch-product-api)
- [TinyLaunch Search API](#tinylaunch-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## TinyLaunch Product API

Fetch one TinyLaunch launch, including description, maker, website, screenshots, and comments.

`GET | POST https://api.piloterr.com/v2/tinylaunch/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A TinyLaunch launch URL or id-slug. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/tinylaunch/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "35667-demoly",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type TinylaunchProduct = {
  id?: number;
  url?: string;
  logo?: string;
  name?: string;
  slug?: string;
  image?: string;
  maker?: string;
  images?: string[];
  tagline?: string;
  upvotes?: number;
  website?: string;
  category?: string;
  comments?: {
    body?: string;
    name?: string;
    handle?: string;
  }[];
  position?: number;
  placement?: string;
  description?: string;
  voting_open?: boolean;
  category_url?: string;
  comment_count?: number;
};

const params = new URLSearchParams({
  "query": "35667-demoly",
});

const response = await fetch(`https://api.piloterr.com/v2/tinylaunch/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as TinylaunchProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/tinylaunch/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "35667-demoly"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": 35667,
  "url": "https://tinylaunch.com/launch/35667-demoly",
  "logo": "https://resources.tinylaunch.com/logos/eceafe228d670bb001adcbb3ddc90dc3.png",
  "name": "Demoly",
  "slug": "35667-demoly",
  "image": "https://www.tinylaunch.com/og/launch/35667-114f0e6b18.png",
  "maker": "Xavier",
  "images": [
    "https://resources.tinylaunch.com/launch-images/88ea6ab4d393d2679c816213a9010411.jpg",
    "https://resources.tinylaunch.com/launch-images/2adb04eb0ba891532527ca97fc656368.jpg"
  ],
  "tagline": "Turn Any Product into a Demo Video with AI Agent.",
  "upvotes": 42,
  "website": "https://demoly.ai/",
  "category": "Video & Content Creation",
  "comments": [
    {
      "body": "Question from the ImageX team: if we upload a real screen recording of a Windows desktop app, can Demoly keep the cursor and every UI sta…",
      "name": "ImageX",
      "handle": "@imagex_media"
    }
  ],
  "position": 1,
  "placement": "1st Place",
  "description": "Demoly is an AI-powered platform that turns websites, product URLs, screenshots, images, documents, and text into professional product de…",
  "voting_open": false,
  "category_url": "https://tinylaunch.com/category/video-content-creation",
  "comment_count": 1
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | integer |  |
| `url` | string |  |
| `logo` | string |  |
| `name` | string |  |
| `slug` | string |  |
| `image` | string |  |
| `maker` | string |  |
| `images` | string[] |  |
| `tagline` | string |  |
| `upvotes` | integer |  |
| `website` | string |  |
| `category` | string |  |
| `comments[]` | object[] |  |
| `comments[].body` | string |  |
| `comments[].name` | string |  |
| `comments[].handle` | string |  |
| `position` | integer |  |
| `placement` | string |  |
| `description` | string |  |
| `voting_open` | boolean |  |
| `category_url` | string |  |
| `comment_count` | integer |  |

## TinyLaunch Search API

List TinyLaunch launches for the current period, a past week, or a keyword.

`GET | POST https://api.piloterr.com/v2/tinylaunch/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A TinyLaunch homepage, a week archive URL, or a keyword. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/tinylaunch/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://tinylaunch.com/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type TinylaunchSearch = {
  results?: {
    id?: number;
    url?: string;
    logo?: string;
    name?: string;
    slug?: string;
    maker?: string;
    tagline?: string;
    upvotes?: number;
    website?: string;
    category?: string;
    position?: number;
    placement?: string;
    voting_open?: boolean;
    category_url?: unknown;
    comment_count?: number;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: unknown;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "https://tinylaunch.com/",
});

const response = await fetch(`https://api.piloterr.com/v2/tinylaunch/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as TinylaunchSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/tinylaunch/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://tinylaunch.com/"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": 29936,
      "url": "https://tinylaunch.com/launch/29936-repolve",
      "logo": "https://resources.tinylaunch.com/logos/9daa256e423df96d53e20553ea2b4a92.webp",
      "name": "Repolve",
      "slug": "29936-repolve",
      "maker": "Nima",
      "tagline": "Personalized gym programs that adapt to your performance",
      "upvotes": 40,
      "website": "https://repolve.com/",
      "category": "Health & Wellness",
      "position": 1,
      "placement": "1st Place",
      "voting_open": true,
      "category_url": null,
      "comment_count": 0
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 18,
    "total_pages": null,
    "total_results": 1029
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | integer |  |
| `results[].url` | string |  |
| `results[].logo` | string |  |
| `results[].name` | string |  |
| `results[].slug` | string |  |
| `results[].maker` | string |  |
| `results[].tagline` | string |  |
| `results[].upvotes` | integer |  |
| `results[].website` | string |  |
| `results[].category` | string |  |
| `results[].position` | integer |  |
| `results[].placement` | string |  |
| `results[].voting_open` | boolean |  |
| `results[].category_url` | null |  |
| `results[].comment_count` | integer |  |
| `pagination` | object |  |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | null |  |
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

- **Startup discovery** — Spot new products and tools as soon as they launch.
- **Competitor watch** — Get alerted when products in your space launch or get featured.
- **Lead generation** — Build lists of new products with their websites and links.
- **Investment sourcing** — Screen early-stage products for deal flow.
- **Market research** — Map categories, pricing and trends among new launches.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — TinyLaunch plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape TinyLaunch?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/tinylaunch/product` **100**, `/v2/tinylaunch/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the TinyLaunch API return?

Each endpoint returns structured JSON: **TinyLaunch Product** — `id`, `url`, `logo`, `name`, `slug`, `image`; **TinyLaunch Search** — `results[]`, `results[].id`, `results[].url`, `results[].logo`, `results[].name`, `results[].slug`.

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

- [BetaList Scraper API](https://github.com/piloterr/betalist-scraper)
- [DevHunt Scraper API](https://github.com/piloterr/devhunt-scraper)
- [Fazier Scraper API](https://github.com/piloterr/fazier-scraper)
- [Indie Hackers Scraper API](https://github.com/piloterr/indiehackers-scraper)
- [Launching Next Scraper API](https://github.com/piloterr/launchingnext-scraper)
- [Microlaunch Scraper API](https://github.com/piloterr/microlaunch-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>TinyLaunch is a trademark of its respective owner. This repository is not affiliated with or endorsed by TinyLaunch. Examples are released under the MIT license.</sub>
