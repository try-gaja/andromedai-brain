---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Is Andromeda Intelligence S.R.L. of Moncalieri the legal entity, with headquarters in Milan?
- [ ] Do 15 specialists in SEO, GEO and AI work at AndromedAI today?
- [ ] Do the "over 500 catalogs optimized" include agencies' client catalogs and markets outside Italy?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Is Stefano Orlando Head of Customer Success, as the site says, rather than Account Manager?
- [ ] Does Vairo Di Pasquale lead AI at AndromedAI while he keeps his role at Scalestack?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Below 30,000 credits a year, is the support plan the only difference between your quotes?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] What does a plan of 1,000 credits a year cost, and a credit at 30,000?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Is 500 products the smallest catalog you take, the bottom band of your audit form?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Do you route agencies, consultancies and PIM vendors to the Partner Program, never selling them the platform?

### [[01-foundations/02-audience/02-segments/01-brands.md]]

- [ ] Do luxury brands let AndromedAI write the SKU descriptions, or only the content around them?

### [[01-foundations/02-audience/02-segments/02-retailers.md]]

- [ ] Does the claims list of a pharmacy or food customer stay the customer's, as your Terms say?

### [[01-foundations/02-audience/02-segments/03-groups-and-enterprise.md]]

- [ ] Is a group or multi-brand account above 30,000 credits a year a customer today?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-ecommerce/profile.md]]

- [ ] Head of eCommerce is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/seo-and-content-manager/profile.md]]

- [ ] SEO and content manager is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/catalog-manager/profile.md]]

- [ ] Catalog manager is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Over which months and from what baseline did Bomboogie gain 1,800% more clicks from AI chats?
- [ ] May the Matassa, Instal, Altaforma and Ausilium figures be quoted with each customer's name?

### [[01-foundations/04-narrative/messaging.md]]

- [ ] Does "Compliant by design" mean the claims rules are built in, the final check the customer's?
- [ ] Can a customer keep its inputs out of the training your Terms allow?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Is the AI Visibility Assessment free, and does its request ask only a work email?
- [ ] Would you fix free the Merchant Center items one account had rejected, as a supplemental feed?

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Is the red #FA4C59 of your tokens the colour for errors, or does another take that role?

### [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]]

- [ ] Would Francesco Burelli and Vairo Di Pasquale post on the platform and the agents, as proposed?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Hypotenuse AI, Salsify and Profound the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
