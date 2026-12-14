---
name: asx-announcements
compatibility: Requires bash, curl, grep, and jq.
description: Use this skill when the user asks about ASX company announcements, filings, or market-sensitive news for Australian listed companies. Fetches announcements by ticker or market-wide with date range, type, and price-sensitivity filters, or browses the company directory.
---

# ASX Announcements

Fetch ASX-listed company announcements.

## Usage

```
scripts/asx-announcements [SYMBOL] [options]
```

| Option                     | Description                                                  |
| -------------------------- | ------------------------------------------------------------ |
| `-d, --date YYYY-MM-DD`    | Sydney date (default: today with `--days-back`).             |
| `--days-back N`            | Scan N days back from date (inclusive).                      |
| `--type TEXT`              | Announcement type regex, case-insensitive (repeatable).      |
| `-p, --price-sensitive`    | Price-sensitive only.                                        |
| `-P, --pages N`            | Pages (default: 1; unlimited with date filter, 0=unlimited). |
| `-l, --limit N`            | Max results (0=unlimited).                                   |
| `--pdf DOCKEY`             | Download PDF by document key.                                |
| `--pdf-dir DIR`            | Directory for PDFs (default: .).                             |
| `--output FILE`            | Output path for `--pdf`.                                     |
| `--directory`              | List company directory.                                      |
| `--name-like TEXT`         | Company name prefix (e.g. A).                                |
| `--industry TEXT`          | Filter by industry (repeatable).                             |
| `--market-cap-bucket TEXT` | Market cap bucket (repeatable).                              |
| `--per-page N`             | Directory items per page (default: 100).                     |
| `--order asc\|desc`        | Directory sort order (default: asc).                         |
| `--order-by FIELD`         | Directory sort field.                                        |

**Examples:**

```
scripts/asx-announcements                                       # all companies today
scripts/asx-announcements --date=2026-05-21 --price-sensitive   # price-sensitive only
scripts/asx-announcements CBA                                   # CBA announcements
scripts/asx-announcements CBA,BHP --date=2026-05-21             # multi-ticker
scripts/asx-announcements --days-back=3 --type "Director's Interest"  # market-wide type search
scripts/asx-announcements --date=2026-12-15 --type substantial -l 10  # date + type
scripts/asx-announcements --pdf DOCKEY --output ~/ann.pdf       # PDF download
scripts/asx-announcements --directory                           # all companies A-Z
scripts/asx-announcements --directory --industry Banks          # banks only
scripts/asx-announcements --directory --name-like A --industry Banks --market-cap-bucket "Large Caps"
scripts/asx-announcements --directory --order-by marketCap --order desc
```

## Gotchas

- **ASX ticker codes only** — resolve names with `--directory` or `yfinance_search`.
- **`--date`** and **`--days-back`** filter on Sydney dates; with neither set, results are not date-filtered.
- **`--type`** matches announcement type strings with a case-insensitive regex; repeatable, any match wins.
- **All modes** support `--date`, `--days-back`, `--type`, `--price-sensitive`, `--pages`, and `--limit`.
- **Market-wide scans** page the market feed backwards and stop at the start date. The feed retains only the latest 10,000 announcements, so older dates return nothing. Slow: about one second per page, so keep date ranges narrow.
- **Multi-ticker** scans each company's feed separately.
- **Output** — one JSON document per page. `--limit` caps total matching items.
- **Zero results** — `{"data":{"items":[]}}` means nothing matched.

## Reference

see `references/industries.md` for valid `--industry` and `--market-cap-bucket` values.
