---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-28 | company | the site's pages, JSON-LD and AI instructions page, the round's press, the founders' profiles, investor portfolios | curl -sL raw HTML, 40 reads; Firecrawl scrape 12; Exa search 8 | the home's counters render mid-animation, no final values; nanabianca.com/portfolio connection closed; the FAQ answers of Creator, Optimizer and the audit open on a click and are not in the raw HTML |
| 2026-11-28 | competitors | competitors' homes, pricing and customers pages, AndromedAI's comparison posts, a rival's comparison page | curl -sL raw HTML, 26 reads; Firecrawl search 6; Exa search 1 | salsify.com/pricing redirects to the home page; hypotenuse.ai/about, the three Italian addresses and tryprofound.com/industries/retail return 404 |
| 2026-11-28 | audience | the customers page, case studies, the logo strip's domains, job ads | curl about 70 reads; Firecrawl jobs 3, search 1, scrape 1; Exa search 4 | job searches at customer-like companies returned no usable rows |
| 2026-11-28 | narrative | the Meta and LinkedIn ad libraries, case studies, the customers' own posts | Chrome about 15 loads, Playwright refused with "Browser is already in use"; curl 46; Exa 8; Firecrawl 1 | Firecrawl refused LinkedIn posts; the LinkedIn library's keyword search with a sector word returned nothing |
| 2026-11-28 | voice | the stylesheet, the logo SVG, the font loading, the blog, LinkedIn posts | curl about 65 reads; Exa 3 searches and 2 fetches; Firecrawl branding 2 | no press kit, six paths 404; /it/how-andromedai-works did not render |
| 2026-11-28 | audience, deeper pass | job ads, EU and Italian regulators' pages, sector observatories, reviews, Reddit | Firecrawl search 11, scrape 3, jobs 4; Exa search 6, fetch 1; curl about 13 | Indeed returned no rows; salute.gov.it a bot wall on curl, read as a search excerpt; EUR-Lex answered a challenge page for the Omnibus directive; Reddit excerpts only, none from these verticals |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
