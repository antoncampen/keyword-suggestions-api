# Keyword Suggestions: Google, YouTube, Bing, Amazon & DuckDuckGo

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-1f6feb)](https://apify.com/antoncampen/keyword-suggestions)
[![MCP](https://img.shields.io/badge/MCP-ready-6f42c1)](https://mcp.apify.com?tools=antoncampen/keyword-suggestions)

> **Where the tool runs:** this is the documentation of a hosted [Apify Actor](https://apify.com/antoncampen/keyword-suggestions). You run it on Apify
> (pay per result, Apify's free plan includes monthly credit), from your code via the Apify API, from no-code tools
> (Make, Zapier, n8n) or from AI agents through Apify's MCP server. The source code is not part of this repository.
> Disclosure: I built this Actor.

## Quick start

**In the browser:** open [Keyword Suggestions on Apify](https://apify.com/antoncampen/keyword-suggestions), fill in the input form and click *Start*.

**Python** (`pip install apify-client`):

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("antoncampen/keyword-suggestions").call(run_input={"keywords": ["air fryer"], "country": "US", "expansion": "questions"})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["keyword"], item["popularityScore"], item["intent"])
```

**JavaScript** (`npm install apify-client`):

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: "<YOUR_APIFY_TOKEN>" });
const run = await client.actor("antoncampen/keyword-suggestions").call({"keywords": ["air fryer"], "country": "US", "expansion": "questions"});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**AI agents (Claude, Cursor, VS Code, any MCP client):** add this remote MCP server and sign in with your Apify account
(or send `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=antoncampen/keyword-suggestions
```

**Tutorial:** [step-by-step article on dev.to](https://dev.to/anton_campen/keyword-research-from-5-autocomplete-sources-in-one-api-call-1f2g)

---
**Keyword research tool that collects real autocomplete keyword ideas from five search engines in one run, merges them into one de-duplicated list, and adds a cross-source popularity score, search intent and topic groups to every keyword.** Type a seed keyword like `air fryer` and get hundreds of long-tail keywords and questions that people really type into Google, YouTube, Bing, Amazon and DuckDuckGo, ready to sort, filter and pivot.

Most autocomplete scrapers cover only Google and return a flat list. This Actor works as a **Google autocomplete scraper, YouTube keyword tool, Amazon keyword tool and Bing/DuckDuckGo suggestion tool at the same time**, and does the analysis for you: where each keyword appears, at which position, how strong it is across engines, what the searcher wants (intent), and which topic cluster it belongs to.

## What you get

- **5 sources in one run**: Google Search, YouTube, Bing, Amazon and DuckDuckGo (plus optional Google Shopping), queried in parallel
- **One clean, merged list**: "Men’s Shoes?", "men's shoes" and "MEN&#39;S SHOES" become one keyword, with every source and position listed
- **Popularity score 0-100**: keywords that rank high in several engines and for several queries come first
- **Search intent per keyword**: informational, commercial, transactional, navigational or local, from transparent English and German rules
- **Topic groups**: `modifier` (what the keyword adds to the seed) and `group` (the shared topic word, e.g. `recipes`, `oven`, `basket`) for keyword clustering and pivot tables
- **SEO-ready fields**: `keyword`, `seed`, `sources`, `sourceCount`, `bestPosition`, `popularityScore`, `wordCount`, `isQuestion`, `intent`, `group`, `modifier`, `expansionQuery`, `depth`, `country`, `language`
- **Expansion modes**: alphabet (seed + a-z, 0-9, plus ä/ö/ü etc.), questions (how, what, why, which ... + seed, "seed vs", "best seed" ...) or both
- **Localized**: 21 countries and question words in 12 languages; each source gets the right country parameters automatically (Google gl/hl, Bing market, local Amazon store, DuckDuckGo region)
- **Long-tail depth**: optionally look up the best suggestions again (depth 2-3), with built-in limits so runs never explode
- **Filters**: exclude terms (whole words, or `brand*` for prefixes), minimum/maximum words, include or skip the seed
- **Fair and predictable**: `maxResults` is shared equally between your seeds, and you pay only for rows you get
- **Robust**: per-source adaptive rate limiting, retries with backoff and Retry-After, IP rotation on blocks, a paused source is probed again later, and if one source fails the others still deliver

## Why this keyword tool

| | Typical autocomplete scraper | This Actor |
| --- | --- | --- |
| Sources | Google only | Google, YouTube, Bing, Amazon, DuckDuckGo (+ Google Shopping) |
| Duplicates across sources | You clean them up | Merged, with sources and positions per keyword |
| Ranking | Raw order per query | Popularity score 0-100 across engines and queries |
| Search intent | No | Yes, rule-based, documented below |
| Keyword clustering | No | `group` and `modifier` per keyword |
| Price | ~$0.90 per 1,000 rows | $1 per 1,000 keywords, merged rows only |

## Sources

| Source | What it tells you | Best for |
| --- | --- | --- |
| Google Search | What people search on Google | SEO, content, Google Ads |
| YouTube | What people search on YouTube | Video titles, tags, channel ideas |
| Bing | What people search on Bing (often 8-10 suggestions per query) | SEO, Microsoft Ads |
| Amazon | What shoppers type into Amazon's search box, per country store | Amazon listings, backend keywords, PPC, product research |
| DuckDuckGo | Privacy-focused search engine suggestions | Extra SEO coverage |
| Google Shopping (optional) | Shopping-flavored Google suggestions | E-commerce, Google Shopping ads |

## Use cases

- **SEO and content marketing**: find long-tail keywords and real questions for blog posts, FAQ sections and topic clusters. Filter `intent = informational` for content ideas, `commercial` for comparison and "best of" pages. Keywords found in several engines are usually solid bets.
- **YouTube keyword research**: see what viewers search on YouTube (review, setup, vs, tutorial ...) and compare it with Google to find video ideas with demand on both.
- **Amazon keyword research**: collect the phrases shoppers type on Amazon in your marketplace (US, UK, DE, FR, IT, ES, CA ...) for titles, bullet points, backend search terms and PPC campaigns. Filter `sources` contains `amazon`.
- **PPC and ads**: build keyword lists from `transactional` and `commercial` keywords, and negative keyword lists from `navigational` and `informational` ones.
- **Keyword clustering**: pivot by `group` to see which topics people combine with your product (e.g. `oven` 57 keywords, `chicken` 15, `toxic` 11 for "air fryer").
- **Market research**: discover which features, brands, problems and comparisons people associate with a product.
- **Automation and AI agents**: schedule it weekly or call it via API or MCP to track new suggestions.

## How to use it

1. Enter one or more **seed keywords**.
2. Pick the **sources**, the **country** and the **expansion** mode.
3. Click **Start**. Results appear in the **Dataset** tab, sorted by popularity score. The `OVERVIEW` record in the key-value store shows statistics per source, intent counts, the top topic groups per seed and the top keywords.

A run with one seed, questions expansion and all five sources takes about 30-40 seconds (85 lookups). Alphabet expansion takes about a minute per seed.

## Input examples

Questions for a blog post or FAQ, all sources, United States:

```json
{
    "keywords": ["air fryer"],
    "sources": ["google", "youtube", "bing", "amazon", "duckduckgo"],
    "country": "US",
    "expansion": "questions"
}
```

German market, alphabet expansion, Google and Amazon, 100 keywords:

```json
{
    "keywords": ["fahrrad"],
    "sources": ["google", "amazon"],
    "country": "DE",
    "expansion": "alphabet",
    "maxResults": 100
}
```

Amazon keyword tool, UK store, long-tail with depth 2, without competitor brands:

```json
{
    "keywords": ["yoga mat", "resistance bands"],
    "sources": ["amazon"],
    "country": "GB",
    "expansion": "alphabet",
    "depth": 2,
    "maxSuggestionsPerSeed": 5,
    "excludeTerms": ["lululemon", "nike*"],
    "maxResults": 2000
}
```

## Output example (one row per keyword)

Real result from a run with `air fryer`, expansion `questions`, all five sources, United States:

```json
{
    "keyword": "air fryer vs convection oven",
    "seed": "air fryer",
    "popularityScore": 60,
    "sourceCount": 4,
    "sources": ["google", "youtube", "bing", "duckduckgo"],
    "positions": { "google": 1, "youtube": 3, "bing": 2, "duckduckgo": 2 },
    "bestPosition": 1,
    "queryCount": 1,
    "wordCount": 5,
    "isQuestion": false,
    "intent": "commercial",
    "group": "oven",
    "modifier": "vs convection oven",
    "expansion": "modifier",
    "expansionQuery": "air fryer vs",
    "depth": 1,
    "country": "US",
    "language": "en",
    "scrapedAt": "2026-12-28T02:00:12.400Z"
}
```

That run returned 443 unique keywords from 85 lookups in 34 seconds (cost: $0.44): 200 informational, 110 commercial, 9 transactional, 4 navigational, 1 local, 119 without a clear intent signal, and 259 questions.

| Field | Meaning |
| --- | --- |
| `keyword` | The suggestion, normalized: lowercase, single spaces, Unicode NFKC/NFC, HTML entities decoded, typographic quotes unified, trailing `?`/`!`/`.` removed |
| `seed` | The seed keyword it was found for |
| `popularityScore` | 0-100, see below |
| `sources`, `sourceCount` | Where the keyword was suggested |
| `positions`, `bestPosition` | Best autocomplete position per source (1 = top suggestion) and the best of them |
| `queryCount` | For how many different queries (seed, seed + letter, question ...) it was suggested |
| `wordCount`, `isQuestion` | For long-tail and question filters (how, what, why, can you ..., wie, warum, comment ...) |
| `intent` | `informational`, `commercial`, `transactional`, `navigational`, `local`, or `null` without a clear signal |
| `modifier` | The words the keyword adds to the seed (`vs convection oven`); German compounds are split (`fahrradhelm` -> `helm`) |
| `group` | The main topic word of the modifier, shared by many keywords of the seed (`oven`) |
| `expansion`, `expansionQuery` | Type of query (`seed`, `alphabet`, `question`, `modifier`, `recursive`) and the exact query that found it first |
| `depth` | 1 for the seed level, 2-3 for recursive levels |
| `country`, `language` | Market of the run |

With **Output format = Raw**, you get one row per `source`, `query`, `position` and `suggestion` instead (with score, intent and group of the merged keyword), for your own analysis.

## How the popularity score works

Autocomplete endpoints do not publish search volumes, but the order of suggestions reflects popularity. The score combines the two signals that matter most, in a way you can check by hand:

1. **Position per source**: #1 = 1.0 point, #2 = 0.9, ... #10 = 0.1, anything below #10 = 0.05. Only the best position in each source counts.
2. **Query bonus**: +0.2 for every additional query the keyword was suggested for (maximum +1.0). A keyword that appears for "standing desk", "best standing desk" and "standing desk with" is clearly a strong term.
3. **Normalize**: `score = 100 x points / (number of sources that answered + 1)`, rounded, at least 1.

Example: #1 in all 5 sources and suggested for 6 or more queries = (5 + 1) / 6 = **100**. Suggested only by Google at #1 for one query = 1 / 6 = **17**. Scores are comparable between runs that use the same sources. This is a relative ranking, **not a search volume**.

## How search intent is classified

Intent comes from transparent word rules in English (always) and German (for German runs), checked in this order; the first match wins:

1. **navigational** (own account): login, sign in, my order, did i buy / anmelden, mein konto, meine bestellung
2. **local**: near me, nearby, open now / in der nähe, öffnungszeiten
3. **transactional**: buy, order, cheap, deal, coupon, sale, for sale, black friday, used (as an adjective), where to get / kaufen, bestellen, günstig, gutschein, rabatt, gebraucht, mieten. Exception: "which/what ... to buy" questions are product research, so they are **commercial**
4. **informational** (content): recipes, ideas, tips, guide, tutorial, meaning / rezepte, ideen, tipps, anleitung. So "best air fryer recipes" is informational
5. **commercial**: best, top, review, vs, compare, alternative, price, cost, worth it, reddit, and which-questions / beste, test, testsieger, vergleich, erfahrungen, preis, kosten
6. **navigational**: app, website, customer service, domains like amazon.com, and single brand-like words that have nothing to do with a multi-word seed ("cosori" for "air fryer")
7. **informational**: every other question, how to, diy, clean, repair, install, not working / reparieren, wechseln, selber machen, quietscht, kaputt

Keywords without any of these signals (e.g. "air fryer with glass basket") get `null` instead of a guess. Rules for other languages use the English list plus the localized question words.

## How topic groups work

For every keyword, `modifier` is what it adds to the seed: seed words are removed (also in plural or glued forms like "airfryer"), and in German, Dutch and Swedish compounds are split at the seed ("kinderfahrrad" -> "kinder"). The `group` is the modifier word that the most keywords of the same seed share, counting singular and plural together ("recipe"/"recipes"); the first word keeps the group unless a later one is more than twice as common. Topic words come first; intent words like "best" or "cheap", numbers and stopwords only become a group if nothing else is left. Intent phrases stay together ("black friday", "near me").

## Pricing

**$1 per 1,000 keywords** (pay per result, no subscription). You pay one event per row in the dataset. Requests, retries, duplicates and failed lookups are free. The Actor stops cleanly when your maximum cost per run is reached, and `maxResults` keeps the cost predictable. If the platform restarts a run (migration), rows already delivered are never charged twice.

## Tips

- **Alphabet** gives the most keywords (37 queries per seed and source). **Questions** gives the best content ideas (17 queries). **All** combines both.
- Use **depth 2** for long-tail research. It only looks up the best `maxSuggestionsPerSeed` new keywords of each keyword, the number of queries per level is capped, and deeper levels are skipped when there are already enough keywords.
- With several seeds, `maxResults` is split equally, so one broad seed does not push out the others.
- Set the **country** for Amazon research: suggestions come from that country's Amazon store (Austria and Switzerland use amazon.de).
- `language` = Auto uses the country's main language. Set it explicitly for e.g. Spanish in the US or French in Switzerland.
- Google can add local results based on the IP location (e.g. city names). For neutral country-level results, keep the default Apify Proxy, or choose a proxy country that matches your market.
- Sort or filter by `sourceCount` to find keywords that are popular everywhere, or by `sources` to find platform-specific ones (e.g. only on YouTube = video opportunity).
- If a source returns errors, check the `OVERVIEW` record. The Actor rotates IPs automatically; if one source keeps blocking, try the RESIDENTIAL proxy group.

## FAQ

**Does this give search volume?** No. Autocomplete endpoints do not expose volumes, and this Actor does not invent them. The popularity score ranks keywords by how prominently they are suggested. Combine the list with a volume tool if you need exact numbers.

**How accurate is the intent?** It is rule-based and transparent (see above), not a black box. It is right for clear signals like "best", "vs", "buy", "near me" or questions, and leaves keywords without a signal empty rather than guessing.

**Why do sources return different suggestions?** Every engine has its own users and its own ranking. That is the point: YouTube shows video intent, Amazon shows buying intent, Google and Bing show general search intent.

**What happens if one source is blocked or down?** The run continues with the other sources. Each source is retried with backoff and new IPs; if it keeps failing it is paused and probed again later. Statistics per source (requests, successful, failed, blocked) are saved in the `OVERVIEW` record.

**What if the run is about to time out?** The Actor stops sending requests shortly before the run timeout and still delivers everything it found so far.

**Why are some keywords missing compared to the website?** Autocomplete is personalized and changes over time. The Actor requests suggestions without cookies or history, which is the neutral view most users get.

**Can I get more than 10 suggestions per query?** Each source returns its usual number (Google, YouTube, Bing and Amazon about 10, DuckDuckGo about 8). Use expansion and depth to get hundreds or thousands of keywords per seed.

## Legal note

This Actor only uses the public autocomplete (search suggestion) endpoints that these search engines serve to every visitor of their search box. It does not log in, does not bypass any access control and does not collect personal data: suggestions are aggregated search phrases. Make sure your use of the data complies with the terms of the respective services and the laws that apply to you.

## Feedback

Missing a source, a language for the intent rules or a feature? Open an issue on the Issues tab. Requests are usually handled within a few days.


---

Topics: seo, keyword-research, autocomplete, google-suggest, youtube, amazon, apify, mcp-server
