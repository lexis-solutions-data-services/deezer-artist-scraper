# Deezer Artist Scraper

![banner](https://i.imgur.com/HTvtOyC.png)

Welcome to the Deezer Artist Scraper! This actor searches Deezer's public catalogue, navigates the available artist endpoints, and returns structured artist profiles including IDs, fan counts, bios, images, social links, on-tour status, and more. Use it to enrich music catalogues, power discovery tools, or monitor artists at scale.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-7KfYDTARMIcqy5ubM-Rp3sQhEgKU-Screenshot_2025-11-14_at_21.31.34.png" alt="Deezer Artist Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/deezer-artist-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.1` |
| **Last Update** | Dec 1, 2025 |

---



The scraper takes either Deezer search terms or artist links, discovers matching profiles, and captures the full public metadata for each artist in a structured format. It keeps track of pagination behind the scenes and respects the `maxItems` limit you set, so runs finish quickly and predictably.


## 💻 Integration Examples

This repository includes example code showing how to integrate the `deezer-artist-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## Use Cases

- **Music catalogue enrichment** – Combine Deezer IDs with your internal database to add fan metrics, bios, and social presence.
- **Artist discovery dashboards** – Track on-tour status, smart-radio availability, or social presence for curated lists.
- **Market research** – Compare fan counts and engagement signals across multiple artists.
- **Monitoring & alerting** – Re-run on a schedule to detect changes in status, biography updates, or social links.

## Input

Provide any of the following fields (see `.actor/input.json` for UI metadata):

- `startUrls` (array, optional): Deezer search or artist detail URLs to seed the crawl (e.g., `https://www.deezer.com/search/taylor-swift`, `https://www.deezer.com/artist/546`).
- `query` (string, optional): Keyword used in Deezer instant search to discover artist IDs.
- `maxItems` (integer, required by schema, default: `20`): Hard limit for artist profiles to output (though each Deezer query only returns up to `10` artists per page).
- `proxyConfiguration` (object, optional): Standard Apify proxy configuration. Useful if Deezer rate-limits your IPs.

### Notes

- Provide at least one of `startUrls` or `query`. Including both is allowed, and all discovered artists share the same `maxItems` cap.
- Each search request only yields 10 artists (one page) given Deezer's pagination cap, so provide additional queries or start URLs if you need broader coverage.
- Deezer's public artist search only exposes one page of results (10 items, offset `10`), so `maxItems` values above `10` may not yield additional artists when you rely on pagination alone.

### Input Example 1: Start URLs (search + detail)

```json
{
  "startUrls": [
    { "url": "https://www.deezer.com/search/gale" },
    { "url": "https://www.deezer.com/en/artist/5195381" }
  ],
  "maxItems": 10
}
```

### Input Example 2: Query mode

```json
{
  "query": "aziz",
  "maxItems": 5
}
```

## Output

Each dataset item looks like:

```json
{
  "url": "https://deezer.com/en/artist/5195381",
  "name": "Galena",
  "id": "5195381",
  "fansCount": 34152,
  "hasSmartRadio": true,
  "images": [
    "https://cdn-images.dzcdn.net/images/artist/e84651f442eacaf4873537281bd346d5/100x100-000000-80-0-0.jpg"
  ],
  "bio": "Галена е една от най-успешните певици в България.\n\nМоже да се похвали с една от най-многобройните фен бази, излизаща и извън границите на страната ни.\n\nИмето й се превръща в еталон за качество, хитовост и нулев компромис.",
  "social": {
    "twitter": null,
    "facebook": "https://www.facebook.com/GalenaMusic",
    "website": null
  },
  "onTour": false,
  "status": "Опа... Опа, опа, опа..."
}
```

## Why use the Deezer Artist Scraper?

- **Flexible** – Start from existing artist URLs or wide keyword searches.
- **Fast** – Stateless HTTP crawler with payload reuse and automatic pagination.
- **Apify-native** – Ready for scheduling, datasets, key-value storage, and webhooks.

## FAQ

- **How many artists can it collect?**  
  As many as Deezer lists for your queries. Set `maxItems` to control quota usage; the crawler stops once the limit is reached.
- **What if the website changes?**  
  Site changes may require updates. Please report issues or request updates.

## Other similar actors

Looking for more music and live-event data sources? Try these actors:

- [Bandsintown Events Scraper](https://apify.com/lexis-solutions/bandsintown-scraper): capture tour schedules, venues, and artist pages from Bandsintown.
- [Dice FM Events Scraper](https://apify.com/lexis-solutions/dice-fm): collect DICE event lineups, venues, and ticket links.
- [TikTok Trending Songs Scraper](https://apify.com/lexis-solutions/tiktok-trending-songs-scraper): track viral audio tracks and metadata from TikTok charts.

---

👀 **Need help or want a custom solution?**

Lexis Solutions is a certified Apify Partner. We can help with custom data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!
