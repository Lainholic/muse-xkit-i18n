# muse-xkit-en — Free login-free X reader (English fork, for Muse)

> **Fork note:** This project is a fork of [Jonnyhlkw/muse-xkit](https://github.com/Jonnyhlkw/muse-xkit), adapted for English-language users and based on the Korean fork muse-xkit-ko. The original copyright belongs to Jonnyhlkw, and the license is MIT (LICENSE kept as-is). The original `hot` command read Chinese platforms (Weibo, Zhihu, Douyin, ...); this fork reads English-language platforms instead, restores the trends default region to global, and translates the docs and output strings to English. Local-only fork, not published on GitHub.

An AI agent reads X for free. No X API key, no account cookies. Read full posts, view replies, fetch account timelines, and search by keyword, one command each. Behind every feature is a fallback chain across several public channels (FxEmbed, Nitter public instances, local SearXNG, RSSHub, reading directly in a browser), so when one channel dies it moves to the next automatically. The `status` command checks every channel at once. Python 3 standard library only. No external dependencies.

## The nine commands

```bash
python3 scripts/xkit.py status                                  # channel status matrix
python3 scripts/xkit.py read <x.com post link>                  # read a post in full
python3 scripts/xkit.py comments <link> [--count 20] [--pages 5] # read replies (full pagination)
python3 scripts/xkit.py scrape <handle> [--count 20] [--json]   # fetch an account timeline
python3 scripts/xkit.py search "<query>" [--count 10] [--export out.md]            # keyword search
python3 scripts/xkit.py trends [--region <slug>] [--count 20] [--export out.md]    # X trends with rank movement (default region: global)
python3 scripts/xkit.py hot [google-trends|google-news|hacker-news] [--export out.md]  # English-language hot lists
python3 scripts/xkit.py watch <keyword...> [--count 20]           # keyword velocity tracking
python3 scripts/xkit.py watch add <kw...> | watch list | watch remove <kw...> | watch check [--count 20]  # watchlist + RISING alerts
python3 scripts/xkit.py sentiment <url> [--count 20] [--pages 5]  # keyword-based reply sentiment
```

Every command ends with `[xkit] channel=... elapsed=...`, telling you which channel actually produced the result and how long it took.

## Channel chains (free first)

| Feature | Channel chain (try in order, fall through on failure) |
|---|---|
| read | FxEmbed v2 status → FxEmbed v1 → Nitter status page (healthy instance) → optional syndication helper → read the page in a browser directly |
| comments | FxEmbed /2/conversation (cursor pagination; one retry on transient failure) → read the page in a browser directly |
| scrape | FxEmbed statuses (with_replies=1, pagination) → optional RSSHub → fail loud |
| search | Nitter public instances (real X search) ∥ local SearXNG site:x.com in parallel (Nitter full-match wins on freshness/stats, SearXNG wins over Nitter partial matches, 6s grace) → FxEmbed search → optional Grok x_search → optional Weir → web search → most recent cached result (marked as cached). Nitter uses health probes + cache + query decomposition + pagination. SearXNG uses local auto-discovery (auto-start possible) and query-language auto-detection (zh/en/ja/ko/es measured) |
| trends | If `--region` is given: trends24.in country page (`<slug>`, post counts included. JS-rendered, so if parsing comes back empty it falls back to FxEmbed global) → FxEmbed /2/trends global; each run snapshots to the state file and prints ▲/▼/NEW and dropped items. Default (no region): FxEmbed global, with the trends24.in worldwide page used if it has a longer list. When all live channels fail, the most recent cached list is shown (marked CACHED) |
| hot | google-trends: Google Trends US public RSS feed / google-news: Google News US top stories public RSS feed / hacker-news: Hacker News front page via the public Algolia API. When the live source fails, the most recent cached list is shown (marked CACHED) |
| watch | Measures per-keyword post count + engagement through the free search chain, compares against a rolling baseline (historical median) in the state file, and classifies as new/RISING/steady/falling. Default state `~/.xkit_en_state.json` (change with `--state` or `XKIT_STATE`). Can be put on a timer for continuous tracking. `watch add|list|remove` manages a persistent watchlist in the state file; `watch check` measures all stored keywords and prints `ALERT:` lines for RISING ones |
| sentiment | Fetches a post's replies (same FxEmbed conversation fetch as `comments`) and scores each reply with English positive/negative word lists (negation-aware, no external API), then prints the positive/neutral/negative split, the overall mood and the most positive/negative examples. A rough mood signal, not a measurement |
| export | `search`, `trends` and `hot` accept `--export <path.md>` and save the results (live or cached) as a Markdown file with title, timestamp, channel/source and items |

## Install for Muse

muse-xkit-en is a Muse skill package (the original is verified usable with Muse). Other agent frameworks that support skill directories can also use it as SKILL.md describes. The script filename is `scripts/xkit.py`, the command name stays xkit.

**Install in Muse:**

```bash
cp -r ~/workspace/muse-xkit-en ~/workspace/custom-skills/muse-xkit-en
```

This English fork is a local-only fork, not on GitHub — cloning the original repo address would install the original (Chinese hot lists), not this fork. Install by copying the local folder.

Once placed in `~/workspace/custom-skills/`, Muse recognises the skill from the SKILL.md frontmatter (name + description). Verify with one command after install:

```bash
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py status
```

If the channel matrix shows OK rows (fxembed / nitter, ...), install is complete. Then telling Muse "read this X post" or "what are people saying on X" calls the commands per the skill routing.

**Enabling optional channels (free channels work without them):**

- **SearXNG search**: Run your own SearXNG with JSON output enabled and set `XKIT_SEARXNG_URL=http://127.0.0.1:8888` (if unset, 127.0.0.1:8888 is auto-discovered, and the start script `XKIT_SEARXNG_START_CMD` points at auto-starts the process once when missing; `XKIT_SEARXNG_AUTOSTART=0` disables auto-start). Index-based, not realtime, and one of two parallel search legs. Recommended engine group: duckduckgo,mojeek,startpage,bing,yahoo; going out via Tor socks5h gives the widest regional coverage.
- **RSSHub fallback**: Run your own RSSHub and set `XKIT_RSSHUB_URL=http://127.0.0.1:1200`. The scrape primary channel falls back here automatically on failure.
- **Grok x_search**: Install the Grok CLI and sign in, and it is auto-detected. Uses your own Grok subscription pool. Only used when all free channels are dead.
- **Weir x-search**: Bring your own Weir CLI and credits, set `XKIT_WEIR_CMD=<path>`. Likewise a last fallback.
- **Tor retry**: If Tor is on the machine, set `XKIT_TOR_PROXY=127.0.0.1:9050`. A failed direct fetch is retried once over the proxy.

## Quick start (run the script directly, no skill install)

Needs: Python 3.8+, curl. Nothing to pip-install.

```bash
cd ~/workspace/muse-xkit-en
python3 scripts/xkit.py status
python3 scripts/xkit.py search "AI agents" --count 5
python3 scripts/xkit.py read https://x.com/jack/status/20
```

Optional channels are enabled with environment variables (unset ones are skipped; free channels keep working).

| Env var | Role |
|---|---|
| `XKIT_SEARXNG_URL` | Local SearXNG address (JSON output required). Enables SearXNG search (if unset, 127.0.0.1:8888 is auto-discovered) |
| `XKIT_SEARXNG_START_CMD` | SearXNG start script path. Auto-starts the process once when missing (`XKIT_SEARXNG_AUTOSTART=0` disables it) |
| `XKIT_STATE` | trends/watch state file path (default `~/.xkit_en_state.json`) |
| `XKIT_CACHE` | result-cache file path (default `~/.xkit_en_cache.json`) |
| `XKIT_CACHE_TTL` | result-cache lifetime in seconds (default `21600` = 6h) |
| `XKIT_RSSHUB_URL` | RSSHub address. Enables the RSSHub scrape fallback |
| `XKIT_TOR_PROXY` | SOCKS5 proxy (e.g. 127.0.0.1:9050). Retries once over it when a direct fetch fails |
| `XKIT_NITTER_HOSTS` | Custom Nitter instance list (comma-separated). Overrides the built-in rotation |
| `XKIT_WEIR_CMD` | Weir CLI path (paid credits channel, bring your own) |
| `XKIT_SYNDICATION_CMD` | Syndication post-reader helper path (bring your own) |

Grok channel auto-detection: enabled only when the Grok CLI is installed and signed in on the machine. Uses your own Grok subscription pool.

## Channel facts (measured 2026-12-11)

- **FxEmbed** statuses requires `with_replies=1`. Without it, upstream returns 404. Occasional transient 404s occur, so it retries once. FxEmbed search upstream once returned 503 "API limitations". It flaps, so it sits third in the free chain.
- **Nitter** public instances do real X search with no login. Upstream zedeus/nitter was archived 2026-10-09 (X legal letters). Community instances change monthly, so treat them as temporary channels. The X guest index returns empty for many multi-term/operator queries (single terms and CJK queries work directly). So xkit uses query decomposition (split into terms, per-term coverage score, all-terms match is full-match) + health-probe cache + cursor pagination. The instance list can be changed with `XKIT_NITTER_HOSTS`.
- **SearXNG** site:x.com is search-engine-index based, not realtime. Use it to find topics and posts, then go deeper with `read`. Query-language auto-detection (kana→ja, Hangul→ko, Hanzi→zh, Spanish word list→es) is the multi-region switch. In the 2026-12-11 five-language test, zh/en/ja/ko/es all returned real posts (7–9s each). The old serial chain only worked for Chinese.
- **trends24.in country pages**: the slug is the country name (`korea`; `south-korea` is a 404). Pages are JS-rendered, so HTML parsing sometimes comes back empty — then it falls back to FxEmbed global trends.
- **hot English sources**: Google Trends US RSS returned 200 in the 2026-12-11 test (public feed, 10 items). Google News US RSS is a public feed. Hacker News front page comes from the public Algolia API.
- **X guest-token search is dead**: guest tokens activate, but every search endpoint 404s, so guest search is blocked upstream. Not used as a channel.
- Tools that need account cookies (twscrape, twikit, RSSHub keyword path) are never used. The no-login rule is absolute for this project.

## Excluded English sources (with reasons)

- **Reddit r/popular JSON**: HTTP 403 bot wall from this machine — excluded.
- **YouTube trending**: Data API key required, and the web page is JS-rendered with bot protection — excluded.
- **Wikipedia most-read**: needs a dated URL for each day, fragile as a standing hot list — excluded.
- **The original's Chinese platforms** (Weibo, Zhihu, Douyin, ...) were read through the newsnow public API; there is no equivalent single public hot-list API for English-language platforms, so this fork fetches each platform directly, like the Korean fork does.

## Rules

- Read-only: never log in to any X account, never post, like, follow, or export cookies.
- Sequential requests. One failure per channel moves to the next; no retry loops. Respect rate limits.
- Name the actual channel in results. If every channel is dead, say so clearly and offer an alternative. Never invent content.

## For AI agents

This repo carries `SKILL.md` (with name + description frontmatter) directly. Copy it to Muse's `~/workspace/custom-skills/muse-xkit-en` and it is recognised as a skill (the original is verified usable with Muse). When an agent reads SKILL.md, it calls the nine commands per the routing rules.

## Safety notes

The original project states it went through semantic-unit safety audits (unit review + independent re-check) each round, and the current protections are as follows (this fork shares the same code base).

- Redirects are https-only and same-host only. Verified before requesting (blocks blind SSRF into internal networks).
- 5MB response-body cap + overall time limit (fetched in a child process; slow-drip responses are killed).
- Every server-returned field is sanitised. Post text and channel passthrough output are marked `<untrusted_post>` to show they are untrusted data, and the marking itself is defanged. Account names, post IDs, media and result URLs are only printed after format validation.
- Grok search channel: query words are limited to literal text, and the Grok session runs with a tool denylist (shell/file edit/file read/web fetch etc. banned) + default permission mode. Residual risk: the denylist does not cover tools the Grok CLI may add in the future. If a Grok session has MCP tools connected, an injected query could theoretically reach an unlisted tool. If that worries you, don't enable the Grok channel (the default free chain does not depend on Grok).
- trends/hot/watch channels: target hosts are hardcoded in the code (api.fxtwitter.com, trends24.in, trends.google.com, news.google.com, hn.algolia.com). region/platform parameters pass whitelist/format validation, and returned titles, links and numbers are sanitised and format-checked before printing. The state file stores only trend names and counts, watch measurement history, registered watch keywords and Nitter host health (no account data), is written atomically (temp file + replace, mode 0600), and falls back to an empty state automatically if corrupted. The result cache (search/trends/hot) stores only already-printed public results locally, also atomically with mode 0600, max 50 entries, and is only read back to display when live channels are down. Hot RSS feeds reject DOCTYPE/ENTITY declarations before parsing, and Hacker News discussion links only use validated alphanumeric objectIDs.

## License

MIT. Original copyright belongs to Jonnyhlkw. All channels are external public services (FxEmbed, Nitter instances, SearXNG, RSSHub, Google Trends/News RSS, Hacker News Algolia API), so availability depends on upstream. Follow each service's and X's terms, and use it only for reading public content.
