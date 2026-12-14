# Paul Tudor Jones Archive (1987–2026)

A structured Markdown index of Paul Tudor Jones's public record: the 1987 documentary, Market Wizards, investor letters such as The Great Monetary Inflation, talks, podcasts, Robin Hood and JUST Capital, and the stories from the cotton pit to Black Monday.

## Browse the archive

- [Catalog](CATALOG.md) for every indexed talk, letter, interview and book.
- [Stories and personal accounts](09-stories-and-personal-accounts/README.md): 37 episodes with verification status and sources.

## Archive statistics

- **Indexed documents:** 12 Markdown files with YAML frontmatter
- **Stories:** 37 sourced episodes
- **Time span:** 1987–2026
- **Machine-readable index:** [`CATALOG.json`](CATALOG.json) and [`CATALOG.md`](CATALOG.md)

## Directory structure

| Directory | Description | Files |
| --- | --- | ---: |
| [`01-letters-and-essays/`](01-letters-and-essays/) | Letters and Essays | 1 |
| [`02-talks/`](02-talks/) | Talks and Speeches | 3 |
| [`03-interviews-and-film/`](03-interviews-and-film/) | Interviews, Books and Film | 6 |
| [`04-philanthropy/`](04-philanthropy/) | Philanthropy | 2 |
| [`09-stories-and-personal-accounts/`](09-stories-and-personal-accounts/) | Stories and Personal Accounts | 37 stories |

## Metadata schema (YAML frontmatter)

```yaml
---
title: "Document Title"
author: "Paul Tudor Jones II"
date: "YYYY-MM-DD"
year: YYYY
category: "speech | interview | letter | meeting | essay | testimony | book | profile"
source: "Publisher or archive"
source_url: "https://..."
full_text_in_repo: false
verification: "..."
---
```

## Coverage and copyright

Tudor's investor letters are private except the few that circulated publicly. The 1987 PBS film Trader was pulled from circulation; it is indexed by reporting only. Summaries are paraphrased; links located December 13, 2026.

## Quick usage

```bash
rg -i "inversion" .
```

```python
import json
c = json.load(open("CATALOG.json"))
print(c["total_documents"], c["total_stories"])
```

## Credits

Leads from Market Wizards excerpts, Bridgespan, Institutional Investor and podcast show notes as linked.
