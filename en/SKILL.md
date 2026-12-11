---
name: muse-xkit-en
description: Read X (Twitter) for free with no login — read posts, replies, account timelines, search X in 5 languages, view X trends (global by default) and track keyword velocity, plus English-language hot lists (Google Trends US, Google News US, Hacker News front page), all without an API key or account cookies. Uses free public channels (FxEmbed, Nitter instances, optional SearXNG/RSSHub). Search/trends/hot results are cached locally and shown (marked as cached) when every live channel is down; search/trends/hot can be exported as Markdown; `watch add|list|remove|check` manages a keyword watchlist with RISING alerts; `sentiment` gives a keyword-based reply-mood summary. Use when the user shares an x.com link, asks what people are saying on X, wants a post's replies, an account's recent posts, or what's trending now. English fork of the original muse-xkit (Jonnyhlkw, MIT), based on the Korean fork muse-xkit-ko.
---

# muse-xkit-en — X toolkit (English fork, Muse skill)

Read X for free with no login. No X API key, no account cookies. Single entry point `scripts/xkit.py`, nine commands, each with a primary channel and a fallback chain baked into the code. Every command ends with `[xkit] channel=... elapsed=...`, so when reporting results, always name the channel that actually produced them. Search, trends and hot results are cached locally (default `~/.xkit_en_cache.json`, 6h TTL, `XKIT_CACHE`/`XKIT_CACHE_TTL` to change); when every live channel is down, the most recent cached result is shown and clearly marked as cached (channel `cached-search` / `cached-trends` / `cached-hot-*`).

Original: [Jonnyhlkw/muse-xkit](https://github.com/Jonnyhlkw/muse-xkit) (MIT license). This English fork is based on the Korean fork muse-xkit-ko: it swaps the `hot` command to English-language platforms, restores the trends default region to global, and translates the docs and output strings to English.

## Install

Needs Python 3.8+ and curl. No external dependencies.

```bash
cp -r ~/workspace/muse-xkit-en ~/workspace/custom-skills/muse-xkit-en   # local-only fork, not on GitHub — do NOT install by cloning the original repo address
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py status   # check the channel status matrix first
```

Optional channel environment variables: `XKIT_SEARXNG_URL` (local SearXNG, JSON output required. If unset, 127.0.0.1:8888 is auto-discovered and can be auto-started once by the start script `XKIT_SEARXNG_START_CMD` points at; `XKIT_SEARXNG_AUTOSTART=0` disables auto-start), `XKIT_RSSHUB_URL` (RSSHub), `XKIT_TOR_PROXY` (SOCKS5 retry), `XKIT_NITTER_HOSTS` (custom Nitter instance list), `XKIT_STATE` (trends/watch state file, default ~/.xkit_en_state.json), `XKIT_CACHE` (result-cache file, default ~/.xkit_en_cache.json), `XKIT_CACHE_TTL` (cache lifetime in seconds, default 21600 = 6h), `XKIT_WEIR_CMD` / `XKIT_SYNDICATION_CMD` (paid/helper channels you bring yourself). If unset, they are skipped and the free channels keep working.

## The nine commands and their fallback chains

```bash
python3 scripts/xkit.py status    # channel status matrix
python3 scripts/xkit.py read <url>
python3 scripts/xkit.py comments <url> [--count 20] [--pages 5]
python3 scripts/xkit.py scrape <handle> [--count 20] [--json] [--include-replies]
python3 scripts/xkit.py search "<query>" [--count 10] [--export out.md]
python3 scripts/xkit.py trends [--region <slug>] [--count 20] [--export out.md]   # X trends + rank movement (default region: global)
python3 scripts/xkit.py hot [google-trends|google-news|hacker-news] [--export out.md]  # English-language hot lists (default: google-trends)
python3 scripts/xkit.py watch <keyword...> [--count 20]          # keyword velocity tracking
python3 scripts/xkit.py watch add <keyword...> | watch list | watch remove <keyword...> | watch check [--count 20]  # persistent watchlist + RISING alerts
python3 scripts/xkit.py sentiment <url> [--count 20] [--pages 5]  # keyword-based reply sentiment (positive/negative/neutral)
```

| Feature | Channel chain (fall through on failure) |
|---|---|
| read | FxEmbed v2 status → FxEmbed v1 → Nitter status page (healthy instance, `main-tweet` block) → optional syndication helper → read the page in a browser directly |
| comments | FxEmbed /2/conversation (cursor pagination, full reply list possible; one retry on transient failure) → read the page in a browser directly |
| scrape | FxEmbed statuses?with_replies=1 (pagination; replies to others excluded by default) → optional RSSHub /twitter/user → fail loud |
| search | Nitter public instances (real X search, health probes + query decomposition + pagination) ∥ local SearXNG site:x.com (language auto-detection) in parallel → FxEmbed /2/search → optional Grok x_search → optional Weir → site:x.com web search → most recent cached result (marked as cached) |
| trends | FxEmbed /2/trends global; if a `--region` is given, trends24.in country page (`<slug>`, post counts included. JS-rendered, so if parsing comes back empty it falls back to FxEmbed global) → FxEmbed /2/trends global; each run snapshots to the state file and prints ▲/▼/NEW and dropped items; when all live channels fail, the most recent cached list is shown (marked CACHED) |
| hot | google-trends: Google Trends US public RSS feed / google-news: Google News US top stories public RSS feed / hacker-news: Hacker News front page via the public Algolia API; when the live source fails, the most recent cached list is shown (marked CACHED) |
| watch | Measures per-keyword post count + engagement through the free search chain, compares against a rolling baseline (historical median) in the state file, and classifies as new/RISING/steady/falling. Can be put on a timer for continuous tracking. `watch add` stores keywords in the state file, `watch list` shows them, `watch remove` drops them, `watch check` measures all stored keywords and prints `ALERT:` lines for RISING ones |

Before any X task, you can check the channel matrix with `status` first.

| sentiment | Fetches replies via FxEmbed /2/conversation (same fetch as `comments`, one retry) and scores each reply with English positive/negative word lists (negation-aware), then prints the positive/neutral/negative split, the overall mood and the most positive/negative examples. No external API. A rough mood signal, not a measurement |
| export | `search`, `trends` and `hot` accept `--export <path.md>` and save the results (live or cached) as a Markdown file with title, timestamp, channel/source and items. The path must end in `.md` |

## Routing rules (judge from the input, don't guess)

1. User pastes an x.com link → `read`. Wants replies → `comments`. Wants the author's recent posts → `scrape`.
2. User asks "what are people saying on X" → `search` (free-first chain. Name the actual channel and pool used in the output). If all script channels are dead, say so and supplement with a site:x.com web search, naming the source.
3. To dig deeper into a found post: open its link from `search` with `read`/`comments` to read the full post and replies.
4. User asks "what's trending now / X trends / what's hot" → `trends` (global by default). English-language hot lists → `hot`. "Is this word trending / rising" → `watch` (must run repeatedly for velocity to show. State: ~/.xkit_en_state.json). "Tell me when this keyword takes off" → `watch add <keyword>` then `watch check` on a timer (ALERT lines for RISING keywords). "How do people feel about this post / what's the vibe in the replies" → `sentiment <url>`. "Save this as a file" → add `--export out.md` to `search`/`trends`/`hot`.

## Channel facts (measured 2026-12-11, English-fork basis)

- FxEmbed statuses requires `with_replies=1`. Without it, upstream returns 404. Occasional transient 404s occur, so it retries once, then falls back.
- FxEmbed search upstream once returned 503 "API limitations". It flaps, so it sits third in the free chain.
- Nitter public instances do real X search with no login. Upstream zedeus/nitter was archived 2026-10-09 (X legal letters). Community instances change monthly, so treat them as temporary channels. The X guest index returns empty for many multi-term/operator queries (single terms and CJK queries work directly). So xkit uses query decomposition (split into terms, per-term coverage scoring, all-terms match judged full-match) + health-probe cache (30 min) + cursor pagination. The instance list can be overridden with `XKIT_NITTER_HOSTS`.
- SearXNG site:x.com: engine group duckduckgo,mojeek,startpage,bing,yahoo fetches real x.com posts. Index-based, not realtime. Query-language auto-detection (kana→ja, Hangul→ko, Hanzi→zh, Spanish word list→es) is the multi-region switch. Korean/Spanish return 0 without a language parameter. Local instance auto-discovery (probe 127.0.0.1:8888/healthz), auto-start possible. In the 2026-12-11 five-language test, zh/en/ja/ko/es all returned real posts (7–9s each). The old serial chain only worked for Chinese.
- trends24.in country page slugs are the country name (e.g. `korea`; `south-korea` is a 404). Pages are JS-rendered, so HTML parsing sometimes comes back empty — then it falls back to FxEmbed global trends.
- hot English sources: Google Trends US RSS (`trends.google.com/trending/rss?geo=US`, public feed, 10 items) returned 200 in the 2026-12-11 test. Google News US RSS is a public feed. Hacker News front page comes from the public Algolia API (no key). Excluded sources: Reddit r/popular JSON (HTTP 403 bot wall), YouTube trending (Data API key required; web page is JS-rendered + bot-walled), Wikipedia most-read (needs a dated URL per day, fragile as a hot list).
- X guest-token search is dead (adaptive/GraphQL search endpoints all 404). Not used as a channel.
- Tools that need X account cookies (twscrape, twikit, RSSHub keyword path) conflict with the no-login rule, so they are not used.

## Boundaries

- Never log in to any X account, never post or export cookies. Public channels only, read-only.
- Grok / Weir are optional paid-pool channels. When on, name the actual channel and pool used in the output; never substitute silently.
- Bulk fetching respects rate limits. Sequential requests, gaps between pages, one failure per channel moves to the next, no retry loops.
- If every channel is dead, say so clearly and offer an alternative. Never invent post content.

## Rollback

xkit is a single-file script. Deleting the repo directory removes it completely; it touches no system settings. Optional channels only read environment variables. Only trends/watch write a file (default ~/.xkit_en_state.json, stores only trend names and counts, watch measurement history, registered watch keywords and Nitter host health; deleting it resets). Search/trends/hot also write the result cache (default ~/.xkit_en_cache.json, mode 0600, max 50 entries, 6h TTL; deleting it only loses the offline fallback) and, with `--export`, the Markdown file you asked for. Other commands write no files. The state file is written atomically with mode 0600. For safety details see the README "Safety notes" (one stated residual risk: the Grok channel tool denylist does not cover MCP tools. If that worries you, don't enable the Grok channel).
