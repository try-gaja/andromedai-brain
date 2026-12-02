---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-28
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-28 | status: active | trust: trusted | weight: 0.75 | source: 01-foundations/02-audience/01-icp/icp.md · https://www.andromed.ai/catalog-audit · https://www.andromed.ai/tools/ai-readiness-score · 05-projects/complete-your-brain/history.md -->

**An account scores from 0 to 100 on how well its catalog, its markets and its product pages fit AndromedAI, read from its site, its LinkedIn page and a job board, with nobody on a call.** [HYPOTHESIS] The weights were set on 2026-11-28 from the ICP and the named customers, with no closed deal read; they are re-derived after the first 20 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy, **10** | the rest of Europe, the UK and the United States, **5** | outside Europe and the United States, **0** |
| 2 | Industry | fashion and luxury, jewelry, beauty and pharma, food and beverages, **5** | home and garden, electronics accessories, sport apparel, **3** | unrelated to consumer products, **0** |
| 3 | Size | 1,000 to 50,000 products online, **25** | 500 to 1,000, or above 50,000, **13** | under 500, **0** |
| 4 | Markets and channels | three or more country and language versions, or a marketplace beside the store, **10** | two markets, or one market with Google Shopping, **5** | one market and the store only, **0** |
| 5 | The role that opens the door | a Head of eCommerce or eCommerce Manager in the role for under a year, **10** | in the role, **5** | no ecommerce role on LinkedIn, **0** |
| 6 | The technographic tell | a product page of the account scoring low on AndromedAI's own AI Readiness Score, attributes only in photos, no FAQ, no product structured data, **20** | a store on Shopify, Salesforce Commerce Cloud, Adobe Commerce or Shopware with a PIM, **10** | none, **0** |
| 7 | Funding or momentum | a new market, a new marketplace or a replatforming in the last six months, **10** | in the last twelve, **5** | none, **0** |
| 8 | Hiring into the function | several ecommerce content, SEO or catalog roles open, **10** | one, **5** | none, **0** |

Row 4 replaces the standard Their customers row, since every account sells to consumers and that row separates nothing; markets and channels multiply the credits a plan covers.

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the headquarters country on LinkedIn and the store's shipping countries |
| Industry | the LinkedIn industry and the store's categories |
| Size | the product URLs counted in the store's sitemap |
| Markets and channels | the language versions in the store's hreflang tags, and the brand's storefront on Amazon, Zalando or other marketplaces |
| The role that opens the door | a LinkedIn title search at the company, with the start date of the role |
| The technographic tell | AndromedAI's free AI Readiness Score run on one product URL, and the store platform read from the page source |
| Funding or momentum | the press, the company's LinkedIn posts, a new country domain or marketplace storefront |
| Hiring into the function | LinkedIn jobs and the careers page |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
