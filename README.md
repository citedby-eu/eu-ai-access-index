# EU AI-Access Index (CitedBy): October and November 2026 runs

Which AI crawlers do popular EU websites ask to stay out in `robots.txt`?

**November 2026 (run 2, read 23 November 2026):** 17.6% of 10,166 popular EU websites block OpenAI's GPTBot, up from 15.3% in October. Spain: 20.3% of 419 sites. Same list, same method: top domains under 25 country-code TLDs (Tranco list 56Z8N), robots.txt read as CitedBot/1.0. Between the two reads, 275 sites started blocking GPTBot and 58 stopped.

**October 2026 (run 1, read 23 October 2026):** 15.3% of 10,426 sites asked GPTBot to stay out; 18.4% blocked at least one of GPTBot, ClaudeBot, Google-Extended and CCBot.

The index records what each site's robots.txt asks AI crawlers to do. It does not measure what any assistant cites or links, and it does not show whether a crawler obeys the file.

## Files

| File | Content |
|---|---|
| `ai-access-index-2026-11.csv` | November: one row per domain, verdict per crawler (robots.txt read on 10,166 of 10,426). |
| `ai-access-index-2026-11-by-country.csv` | November by country-code domain with 95% intervals, the October share, and how many sites started or stopped blocking GPTBot. |
| `ai-access-index-2026-10.csv` | October: one row per domain (14,650 probed, robots.txt read on 10,426). |
| `ai-access-index-2026-10-by-crawler.csv` | October: share of sites that block each crawler, and share that name it. |
| `ai-access-index-2026-10-by-country.csv` | October by country-code domain, with 95% intervals. |
| `ai-access-index-2026-10-by-cms.csv` | October by CMS signature found in the home page (a signature, not a verified platform). |

Method, limits and the full write-ups:
- November 2026: https://citedby.eu/data/ai-access-index-2026-11
- October 2026: https://citedby.eu/data/ai-access-index-2026-10

## Licence and citation

CC BY 4.0. Cite as "CitedBy AI-Access Index, November 2026" with a link to https://citedby.eu/data/ai-access-index-2026-11

The crawl is repeated each month on the newest Tranco list; the latest run is always at https://citedby.eu/data/ai-access-index

Check which AI crawlers your own robots.txt blocks, free: https://citedby.eu/tools/ai-crawler-check?utm_source=github&utm_medium=referral&utm_campaign=hero_links_202612&utm_content=gh_ai_access_index

Contact: hello@citedby.eu
