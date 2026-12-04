---
status: emergent
scope: company
description: "AndromedAI voice evidence from 70 public sources"
last-reviewed: 2026-11-28
tags: [research, onboarding]
related: []
---

# AndromedAI, voice from public sources

Fetched 2026-11-28, 70 sources: 52 pages of https://www.andromed.ai/ (English default and Italian under /it/), and 18 LinkedIn URLs read through Exa (the company page, three founders and the head of sales). Every fact below was fetched on 2026-11-28. The earlier competitors file ([[05-projects/complete-your-brain/01-research/2026-11-28-andromedai-competitors.md]]) was not re-read for ad copy: no Meta or LinkedIn ad library result was held for this company, so the ads row is `Not found`.

Tool key used in the lines: `curl` is a raw HTML fetch with a Mozilla user agent, `exa` is an Exa fetch or search result, `firecrawl` is the scraper's branding format. A line marked `observed` is a fact displayed on a surface, `said` is the company or a named person in their own words, `reported` is a third-party record (the Exa profile mirror of a LinkedIn page).

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

### Logo
- The header logo is an inline SVG with the accessible name "AndromedAI", a wordmark in the viewBox 0 0 292.2 40, drawn in two fills: #16151A for the letters and #5E56FC for the accent shape. · observed · https://www.andromed.ai/ · curl
- The favicon and the light and dark tab icon are one PNG, https://framerusercontent.com/images/lYBLNIHGs0CTN7xmt07wh1bF8c.png, and the apple touch icon is https://framerusercontent.com/images/NQcFBaESGRvVm4FrH0is1ytEw8I.png. · observed · https://www.andromed.ai/ · curl
- The scraper returned a different logo file for the home page, https://framerusercontent.com/images/JWGSrxdp744M2bIfjNnSr9BK6g.webp, and the favicon PNG as the logo of /solutions/brands. · observed · https://www.andromed.ai/ · firecrawl
- The social share image is https://framerusercontent.com/images/SvYjqMq6lnYqJVw3VKqE41IEVw.webp. · observed · https://www.andromed.ai/ · firecrawl
- The logo SVG's own colour matches the stylesheet token, so there is no difference to record between the file and the stylesheet. · observed · https://www.andromed.ai/ · curl

### Colours
- The home page's compiled CSS holds #5e56fc 147 times, #000 121, #16151a 92, #fff 79, #a1a1aa 28, #fafafa 26, #8a8a92 22, #707070 14, #e6e4fc 13, #e7e7ec 13, #f7f7f9 12, #eeeef2 12, #f1f0fd 12, #f9f9f9 12, #f4f3fe 11, #ecebfd 11 and #4b42f5 8 times. · observed · https://www.andromed.ai/ · curl
- The brand colour is #5e56fc, a violet, the only chromatic value that repeats. Its darker state #4b42f5 appears 8 times, and its tints (#e6e4fc, #f1f0fd, #f4f3fe, #ecebfd, #e4e2fe) appear 10 to 13 times each, plus rgba(94,86,252,.12) 18 times. · observed · https://www.andromed.ai/ · curl
- The ink colour is #16151a (92 uses, and the wordmark fill), the page background is #fafafa (26 uses, the token also used by `body`), and the greys are #a1a1aa, #8a8a92, #707070, #5b5b63. · observed · https://www.andromed.ai/ · curl
- On /solutions/brands the same count reads #5e56fc 580, #16151a 349, #71717a 201, #a1a1aa 199, #e7e7ec 131, and on /platform #16151a 91, #5e56fc 90, #fafafa 47, #18181b 28, #64748b 26. · observed · https://www.andromed.ai/solutions/brands · curl
- The Framer token block declares a second accent, #f7fc7f (a pale yellow-green), and also #673ae4, #0c2240, #83ca16, #be26d1, #fa4c59, #3b81f4; #f7fc7f appears once in the whole home page HTML, so it is declared and not visibly used. · observed · https://www.andromed.ai/ · curl
- The scraper's branding format returned primary #5E56FC, accent #5E56FC, link #5E56FC, background #FAFAFA, text #565559 and secondary #E7E6FA on the home page, and secondary #E3E1F0 on /solutions/brands, with a confidence of 0.97 and 0.98. · observed · https://www.andromed.ai/ · firecrawl
- The values #565559, #E7E6FA and #AAAAAC the scraper returned appear zero times in the stylesheet, and #E3E1F0 appears 6 times on the inner page only; they are derived values and the files win. · observed · https://www.andromed.ai/ · curl
- The scraper's primary button: background #5E56FC, text #FAFAFA, border radius 8px; the card radius it returned is 12px on the home page and 10px on the inner page. · observed · https://www.andromed.ai/solutions/brands · firecrawl

### Typefaces
- The site is built in Framer ("Made in Framer", generator Framer 2dea36b, published Nov 27, 2026, 3:01 PM UTC). · observed · https://www.andromed.ai/ · curl
- The stylesheet imports Space Grotesk at weights 400, 500 and 600 from Google Fonts (`family=Space+Grotesk:wght@400;500;600`), General Sans at 400, 500 and 600 from Fontshare (`f[]=general-sans@400,500,600`), and Cormorant Garamond at 500 and 600 from Google Fonts. · observed · https://www.andromed.ai/ · curl
- The home headline class `.ai-h1` is set in Space Grotesk, weight 400, size min(10cqw,135px), line height .94 and letter spacing -.065em, colour #000. · observed · https://www.andromed.ai/ · curl
- By declarations, Inter and Inter Display (weights 100 to 900, Framer's default font files) 130 and 126 times, Space Grotesk 83, General Sans 15, Cormorant Garamond 21 on /solutions/brands; the face used for body text is Inter, General Sans or the system sans depending on the block. · observed · https://www.andromed.ai/ · curl
- The scraper reported Space Grotesk as the heading face and General Sans as the body face on the home page, and General Sans for both on /solutions/brands, at 135px for the home h1 and 44px for the inner h1. · observed · https://www.andromed.ai/ · firecrawl

### Design system
- No public UI kit's token block is present: the colours come from Framer tokens (`--token-...`), with #5e56fc as the first token. · observed · https://www.andromed.ai/ · curl
- Several greys hardcoded in components match Tailwind's default zinc, slate and gray scale (#a1a1aa, #71717a, #18181b, #64748b, #4b5563, #111827), so inline components use utility-class greys beside the Framer tokens. · observed · https://www.andromed.ai/solutions/brands · curl
- A press kit or brand page was probed at /press, /brand, /brand-kit, /press-kit, /media and /brand-assets and each returned 404; the sitemap lists none, and the footer links none. Nothing was downloaded. · observed · https://www.andromed.ai/sitemap_en-US.xml · curl

### Do and do not
Not found: a published do and do not list. The rows below are what the surfaces show.
- "Humans stay in control. AI does the heavy lifting. Teams review and approve every change before it goes live." · said · https://www.andromed.ai/about · curl
- Every number on the pages that quote a market figure carries its source beside it, for example "Adobe Analytics, Q1 2026" and "Profound, July to September 2026". · observed · https://www.andromed.ai/ · curl
- Every blog article ends with a "Sources" list, 11 sources on the AEO article. · observed · https://www.andromed.ai/blog/aeo-vs-seo-vs-geo · curl
- Customer proof is given as before and after, with the measurement window: "comparing performance in the month before optimization (PRE) against the month after (POST)". · said · https://www.andromed.ai/case-studies/semprefarmacia-469-more-sales-85-less-time-the-math-behind-ai-catalog-optimization · curl

### Voice principles
- The company states four beliefs on its about page: "Product data is the new storefront", "Results over output", "Built for catalogs" and "Humans stay in control". Each is followed by one plain sentence, for example "AI agents never see your photos or your store design. They read your data, so that is where we work." · said · https://www.andromed.ai/about · curl
- The hero and section copy is built on short parallel sentences and on the pattern of a negation followed by a reversal: "Shoppers stopped searching. They ask AI what to buy." and "AI answers with three products. Not ten links." · said · https://www.andromed.ai/ · curl
- The home page stages the problem as a message inbox: "248 unread messages about your catalog", then "We know. Your team is already underwater." · said · https://www.andromed.ai/ · curl
- The home page counts suppliers in the first person plural: "Today your catalog needs five suppliers. We are all five. In one partner." · said · https://www.andromed.ai/ · curl
- Article openings state a stake in the first lines, for example "Three companies are racing to sell you something inside an AI conversation. None of them are doing it the same way." · said · https://www.andromed.ai/blog/ad-formats-in-ai-chat-a-cross-platform-breakdown-of-google-chatgpt-copilot · curl
- Article descriptions promise a method, for example "This is the map we use with ecommerce teams, and it ends on the layer that decides whether an AI assistant recommends your products." · said · https://www.andromed.ai/blog/aeo-vs-seo-vs-geo · curl
- The CEO writes on LinkedIn with arrows and numbered steps, one idea per line, and opens with a claim: "The market has changed. Product catalogs haven't." · said · https://www.linkedin.com/posts/alberto-barberis-403b00196_andromedai-makes-your-catalog-ready-for-agentic-activity-7420385800728526848-1Pkh · exa
- The CEO flags his own inference: "to be clear, what follows is an educated guess on my part, not an official announcement or confirmed roadmap". · said · https://www.linkedin.com/posts/alberto-barberis-403b00196_agenticcommerce-activity-7475438851960987651-6odt · exa
- The CEO takes a position against the consensus: "In the vision often promoted across consulting reports, Agentic Commerce means AI agents independently comparing products... It's a fascinating vision. But in reality, the model struggles around one fundamental question: why would users want to hand over the entire buying process to AI?" · said · https://www.linkedin.com/feed/update/urn:li:activity:7462392880775581697 · exa
- The CEO uses a news opener in capitals with an emoji: "🚨 BREAKING: every brand can now have its own AI commerce agent." · said · https://www.linkedin.com/posts/alberto-barberis-403b00196_breaking-every-brand-can-now-have-its-activity-7503006475087253504-HDJq · exa
- The Italian launch post by a co-founder opens with a feeling and a verb of action: "Oggi è un giorno importante per noi! Lanciamo Creator". · said · https://it.linkedin.com/posts/stefanoorlando_oggi-%C3%A8-un-giorno-importante-per-noi-lanciamo-activity-7395003807035846656-2q7g · exa
- The Italian site copy uses the informal "tu" ("il tuo catalogo", "Scopri", "Richiedi"). · observed · https://www.andromed.ai/it/ · curl

Not found: a pre-publish checklist or a style guide published by the company.

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

### Main tagline
- "Every product. Every category. Every channel. Every language. One partner." · said · https://www.andromed.ai/ · curl
- "Ogni prodotto. Ogni categoria. Ogni canale. Ogni lingua. Un solo partner." · said · https://www.andromed.ai/it/ · curl
- The page title on both languages is "AndromedAI - Win Agentic Commerce". · observed · https://www.andromed.ai/ · curl

### Public phrase
- "Agentic Commerce Optimization for brands and retailers. We make every product easy for AI agents to find, understand and recommend." (footer, all pages) · said · https://www.andromed.ai/ · curl
- "Agentic Commerce Optimization per brand e retailer. Rendiamo ogni prodotto facile da trovare, capire e consigliare per gli agenti AI." · said · https://www.andromed.ai/it/ · curl
- "AndromedAI is the world's leading Agentic Commerce Optimization platform, helping brands and retailer optimize every product page, in every language, based on what shoppers search on Google and ask AI." (LinkedIn About, as mirrored) · reported · https://www.linkedin.com/company/andromedai/ · exa
- The CEO's LinkedIn headline: "CEO @AndromedAI | ex-Google | Helping brands win Agentic Commerce | Forbes U30." · said · https://www.linkedin.com/posts/alberto-barberis-403b00196_the-new-agentic-commerce-funnel-activity-7467887811120193536-CRo6 · exa
- A co-founder's LinkedIn headline: "Co-Founder AndromedAI | Catalog optimization for SEO, Agentic Commerce, and Shopping campaigns." · reported · https://linkedin.com/in/stefanoorlando · exa

### Website headlines
Each row is the headline and the line under it as published, English first, then Italian.

| Page | Headline | Under the headline |
|---|---|---|
| Home, EN | "Every product. Every category. Every channel. Every language. One partner." | "Specialists in SEO, GEO and localization, working with AI agents on our own platform, so every product in your catalog gets found and chosen." |
| Home, IT | "Ogni prodotto. Ogni categoria. Ogni canale. Ogni lingua. Un solo partner." | "Specialisti in SEO, GEO e localizzazione che lavorano con agenti AI sulla nostra piattaforma proprietaria, perché ogni prodotto del tuo catalogo venga trovato e scelto." |
| Home, section "Who we are", EN | "Your end-to-end catalog partner," | "combining human expertise with proprietary AI to manage every stage of your catalog's lifecycle." |
| Home, section "Why now", EN | "Shoppers stopped searching. They ask AI what to buy." | "AI answers with three products. Not ten links." |
| Home, section "Why now", IT | "I clienti non cercano più. Chiedono alle AI cosa comprare." | "L'AI risponde con tre prodotti. Non con dieci link." |
| Home, section "Why AndromedAI", EN | "Today your catalog needs five suppliers. We are all five. In one partner." | "Specialists and AI agents working on one platform. That is how one partner does the work of five, across your entire catalog." |
| Home, section "A new kind of partner", EN | "Specialists, AI agents and one platform. Working as a single team." | "People who own the result" and "Agents that do the work at catalog scale" |
| Home, section "How we work", EN | "From the first audit to every channel, with one team" | "We run the whole catalog lifecycle with you. Specialists set the direction, AI agents do the work at scale, and the platform keeps every page connected." |
| Home, section "Customers", EN | "What our customers achieve, in their own words" | none |
| Home, section "Resource Center", EN | "Everything you need to win AI Shopping." | "Guides, research and real customer results on how AI shopping agents choose products, and what your catalog needs to be the one they recommend." |
| Platform, EN | "The growth platform for Agentic Commerce" | "Everything you need to make your product catalog ready for Agentic Commerce." |
| Platform, IT | "La piattaforma AI che porta i tuoi prodotti nell'Agentic Commerce." | "AndromedAI aumenta traffico e conversioni dalle chat AI, aiutando il tuo brand a vincere la sfida dell'Agentic Commerce." |
| Features, EN | "Every feature you need for Agentic Commerce Optimization" | "One platform to analyze, create, optimize and publish every product and category page, so AI agents and search engines can find, understand and recommend your catalog." |
| Why AndromedAI, EN | "The only platform built for every layer of Agentic Commerce Optimization" | "AI agents recommend the products they understand. Making thousands of product pages understandable takes more than an AI writer: it takes product data infrastructure, guardrailed AI agents, real search data and ACO know-how. AndromedAI brings all four into one platform." |
| Brands, EN | "Make your brand the one AI recommends" | "From tech packs, line sheets and PLM exports to every channel you sell on. AndromedAI turns your product development data into complete, on brand product pages that AI assistants can recommend." |
| Brands, IT | "Fai del tuo brand quello che l'AI consiglia" | "Da tech pack, line sheet ed export dal PLM a ogni canale in cui vendi." |
| Retailers, EN | "Thousands of SKUs. Every one ready for AI shopping." | "Supplier data is incomplete and identical to every competitor's. AndromedAI enriches it from the web, your databases and product images, then makes every listing unique, for your store, your Shopping feeds and every marketplace." |
| Retailers, IT | "Migliaia di SKU. Ognuno pronto per lo shopping con l'AI." | "I dati dei fornitori sono incompleti e identici a quelli di ogni concorrente." |
| Agencies and Partners, EN | "Give every eCommerce client more value from their catalog" | "Add AI readiness audits and catalog optimization to your services. Your team delivers more for every client, in less time, with results you can show them." |
| Agencies and Partners, IT | "Dai a ogni cliente eCommerce più valore dal suo catalogo" | "Aggiungi ai tuoi servizi gli audit di AI readiness e l'ottimizzazione del catalogo." |
| Customers, EN | "Brands and retailers winning the AI recommendation" | "From fashion to pharmacy and grocery, eCommerce teams use AndromedAI to get found by AI assistants, convert better and launch products faster." |
| Customers, IT | "Brand e retailer che vincono la raccomandazione dell'AI" | "Dalla moda alla farmacia fino al grocery, i team eCommerce usano AndromedAI per farsi trovare dagli assistenti AI, convertire meglio e lanciare i prodotti più velocemente." |
| About, EN | "We make product catalogs ready for AI shopping" | "AndromedAI is the Agentic Commerce Optimization platform. We help brands and retailers make every product page complete, accurate and easy for AI assistants to understand and recommend." |
| About, IT | "Rendiamo i cataloghi prodotto pronti per lo shopping con l'AI" | "AndromedAI è la piattaforma di Agentic Commerce Optimization." |
| Careers, EN | "Help build the platform for Agentic Commerce" | "AI assistants are changing how people shop. We are a small team building the platform that gets product catalogs recommended, and we are looking for people who want to shape a new category." |
| Careers, IT | "Aiutaci a costruire la piattaforma per l'Agentic Commerce" | "Gli assistenti AI stanno cambiando il modo in cui le persone fanno acquisti." |
| How it works, EN | "The life of a product page" | "From the warehouse to the shopper's screen, every product goes through nine jobs before it sells. Here is each one, how it is usually done, and how AndromedAI does it." |
| Blog, EN | "Agentic commerce, explained as it happens" | "Analysis of every launch, report and number that changes how AI agents shop, and what it means for your product catalog." |

Sources of the table: https://www.andromed.ai/ , https://www.andromed.ai/it/ , https://www.andromed.ai/platform , https://www.andromed.ai/it/platform , https://www.andromed.ai/features , https://www.andromed.ai/why-andromedai , https://www.andromed.ai/solutions/brands , https://www.andromed.ai/solutions/retailers , https://www.andromed.ai/solutions/agencies-partners , https://www.andromed.ai/customers , https://www.andromed.ai/about , https://www.andromed.ai/careers , https://www.andromed.ai/how-andromedai-works , https://www.andromed.ai/blog and their /it/ twins · said · curl

### Where the two languages differ
- The English home page meta description reads "The world's first platform built for Agentic Commerce Optimization (ACO). AndromedAI is the first platform designed to optimize product pages for SEO, Ads, and Agentic Commerce." and the Italian one reads "AndromedAI è la prima piattaforma progettata per ottimizzare le pagine prodotto per SEO, Ads e Agentic Commerce. Attraverso un approccio data-driven, analizza ciò che gli utenti cercano su Google e chiedono all'AI sui prodotti, ottimizzando continuamente le PDP per massimizzare le conversioni." · said · https://www.andromed.ai/ and https://www.andromed.ai/it/ · curl
- The call to action in the hero is "Request your AI Visibility Assessment" in English and "Richiedi il tuo AI Visibility Assessment" in Italian; the footer and about page call is "Get a Free Catalog Audit" and "Richiedi l'audit gratuito del catalogo"; the nav calls are "Book a demo" and "Prenota una demo", "Log in" and "Accedi", "Sign up" and "Registrati". · said · https://www.andromed.ai/ · curl
- The English and the Italian platform pages carry different headlines, not a translation of each other (see the table). · observed · https://www.andromed.ai/platform · curl
- Some Italian pages keep English strings: the Italian footer link "Optimize Merchant Center feeds", the line "Over 500 catalogs optimized for Agentic Commerce, Search and Shopping." on customers, features, why and about, the home "Latest analysis" titles "LLM SEO for Ecommerce: What Makes ChatGPT Recommend a Product (2026 Research)" and "The First Agentic Black Friday: What the Numbers Say and What to Fix in Three Weeks", and the tool "AI Readiness Score: Free Check for Your Product Pages". · observed · https://www.andromed.ai/it/ · curl
- The Italian testimonial of Semprefarmacia is a different text from the English one: English "Built on custom AI agents and rigorous fine-tuning. AndromedAI's technical precision and expertise made all the difference." and Italian "Il progetto ha posto le sue fondamenta sulla creazione e istruzione di agenti AI secondo le nostre rigide linee guida. Non abbiamo semplicemente allargato il traffico in modo indistinto, ma abbiamo intercettato utenti iper-qualificati e pronti all'acquisto." · said · https://www.andromed.ai/ and https://www.andromed.ai/it/ · curl
- The Italian /it/how-andromedai-works did not render (one line returned). · observed · https://www.andromed.ai/it/how-andromedai-works · curl
- A block of copy appearing word for word on several surfaces: "Agentic Commerce Optimization for brands and retailers. We make every product easy for AI agents to find, understand and recommend." (the footer of every page). · observed · https://www.andromed.ai/ · curl
- One action appears under several names: "Request your AI Visibility Assessment", "Get a Free Catalog Audit", "Free AI Readiness Audit", "Get your free AI Readiness Audit", "Get your free audit", "Free Catalog Audit". · observed · https://www.andromed.ai/ · curl
- The product is named in several ways: "Agentic Commerce Optimization (ACO)", "GEO", "AI Readiness", and the suites "Creator" (launched 2025-11-14) and "Optimizer" (launched 2026-04-28). · said · https://it.linkedin.com/posts/alberto-barberis-403b00196_oggi-lanciamo-%F0%9D%97%A2%F0%9D%97%BD%F0%9D%98%81%F0%9D%97%B6%F0%9D%97%BA%F0%9D%97%B6%F0%9D%98%87%F0%9D%97%B2%F0%9D%97%BF-la-nuova-activity-7454782742157942784-RpLs · exa

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

### Who publishes, and as what
- All 29 blog articles carry the byline "Alberto Barberis, Founder and CEO, AndromedAI", with the note "Before AndromedAI he worked at Google. He writes about how AI shopping agents choose products and what brands and retailers need to change in their catalogs." The articles are written in the company voice ("we", "our platform") under his name. · said · https://www.andromed.ai/blog · curl
- The two announcements pages, the funding round of 2025 and the partnership of 2026-11-10, are signed by the same person; the partnership article carries the byline "Alberto Barberis, Founder and CEO, AndromedAI, November 10, 2026". · said · https://www.andromed.ai/announcements/highstreet-andromedai-partnership · curl
- The funding announcement names four founders: "Founded by Alberto Barberis (ex-Google), Francesco Burelli, Vairo Di Pasquale, and Stefano Orlando". · said · https://www.andromed.ai/announcements/andromedai-raises-1-1m-for-agentic-commerce-optimization · curl
- Founder roles on LinkedIn: Alberto Barberis, Founder and CEO; Stefano Orlando, Co-Founder and Account Manager; Francesco Burelli, CoFounder and CTO; the role of Vairo Di Pasquale was not found. · reported · https://www.linkedin.com/company/andromedai/ · exa
- Alberto Barberis posts as himself, with opinions and numbers, on the market and the product: 12 posts dated 2026-01-13, 2026-01-23, 2026-03-26, 2026-04-28, 2026-05-19, 2026-05-28, 2026-06-03, 2026-06-24, 2026-07-14, 2026-09-08, 2026-11-02 and 2026-11-09 were read. His subjects: how AI shopping changes the funnel, the case against full delegation of payment to AI, Claude product cards and Merchant Center feeds, the Anthropic commerce agents, the Adobe conversion data, the launch of Optimizer, the Semprefarmacia result, his talk at Google Startup Day 2026 in Dublin. · said · https://www.linkedin.com/posts/alberto-barberis-403b00196_the-new-agentic-commerce-funnel-activity-7467887811120193536-CRo6 · exa
- Stefano Orlando posts as himself, in Italian, on the company's milestones and events: the 1.1 million euro round (2025-10-01), the Creator launch (2025-11-14), We Make Future in Bologna (2025-06-05), Netcomm Forum (2025-04-15), and the team's origin (2025-03-12). · said · https://it.linkedin.com/posts/stefanoorlando_felice-ed-emozionato-di-condividere-una-activity-7379043665396133888-1fnt · exa
- Francesco Burelli posted once on the round (2025-10-01), in Italian, and otherwise comments on Alberto's posts ("Great results!", 2026-07-14). · said · https://it.linkedin.com/posts/francesco-burelli-08b25294_andromedai-ha-chiuso-%F0%9D%9F%AD%F0%9D%9F%AD%F0%9D%97%A0-di-pre-seed-activity-7379131977041448960-mf_p · exa
- Lorenzo Lato, Head of Sales, posts in English on AI traffic numbers and the page-readability bottleneck (2026-09-08) and announced his role on 2026-07-20. · said · https://www.linkedin.com/posts/lorenzolato_agentic-commerce-is-the-shift-from-people-activity-7502994998217469952-aFdC · exa
- The company page mostly reshares: of 22 entries listed for 2026-10-20 to 2026-11-20 on the company page, 21 are marked Reshared (the founder's posts and the guides republished) and one, the Highstreet.io partnership of 2026-11-10, is marked Posted. · reported · https://www.linkedin.com/company/andromedai/ · exa
- The background the viewpoints come from: Alberto Barberis, "Senior Account Manager eCommerce & AI at Google, AI Privacy and Measurement Specialist - GA4 Lead at Google, and Account Manager at Google"; Stefano Orlando, marketplace and eCommerce roles at Accenture Song, Monclick and Tavola; Francesco Burelli, technical leader at Mia-Platform. · reported · https://www.linkedin.com/posts/alberto-barberis-403b00196_agenticcommerce-activity-7475438851960987651-6odt · exa
- Proposal, not observed: one line per function the company's careers page lists. Engineering (Senior AI Engineer): how the six AI agents are built and what broke. Sales (Head of Sales, UK and US Sales Leads, Business Development Representatives): the conversations with catalog teams. Growth (Head of Growth): what the audit finds on three product URLs. Customer Success (UK, US, Measurement and Attribution Consultant): what changed after optimization, with the measurement window. Finance (CFO): none. The founder: the decision and the reason. · observed · https://www.andromed.ai/careers · curl

### The three pillars, from the 29 articles and the founders' posts
This is the grouping of what was published, in the order the problem, the offer, the people. It is a count of subjects, not a company statement. The blog's own filter reads: Agentic Commerce Optimization 6, AI Shopping Agents 8, Product and Category Pages 2, Product Data and Feeds 7, Ecommerce SEO 3, AI Traffic and Measurement 3, All 29. · observed · https://www.andromed.ai/blog · curl

- P1, the problem, 13 articles: shoppers have moved to AI and the catalog is the weak point. Titles include "AI Traffic: A Sector-by-Sector Breakdown of LLM Referral Growth in Retail", "The First Agentic Black Friday: What the Numbers Say and What to Fix in Three Weeks", "Who owns Agentic Commerce Optimization? Nobody yet. That's the real bottleneck for brands.", "Amazon's Q2 just ended the debate: Agentic Commerce converts at scale", "The McKinsey Agentic Commerce Report: A $3 to $5 Trillion Signal Retail Cannot Ignore", "Visa x OpenAI: Agentic Commerce Payments Just Became Real", "Claude Agentic Commerce Is Here: What Product Cards in AI Answers Mean for Your Catalog", "Anthropic goes all-in on Commerce: two open-source Agents for brands ready to build", "Ad Formats in AI Chat: A Cross-Platform Breakdown of Google, ChatGPT and Copilot", "How Agentic Commerce Went From Concept to Infrastructure in 9 Months", "The First Agentic Commerce Q4 is here. This is what Google says you need to Win", "The Era of AI-Powered Shopping and Agentic Commerce has Begun", "LLM SEO for Ecommerce: What Makes ChatGPT Recommend a Product (2026 Research)". · observed · https://www.andromed.ai/blog · curl
- P2, the offer and how it solves it, 16 articles: fixing product data, pages and feeds, and choosing tools. Titles include "GEO vs SEO: What's Different for Ecommerce", "AEO vs SEO vs GEO vs ACO: The Four Acronyms Explained", "GTINs Explained: When You Need Them and What to Do Without", "Google Product Category: How to Map Product Descriptions to a Category Taxonomy", "FAQ Schema on Product Pages: Still Worth It in 2026?", "llms.txt for Ecommerce: Does Your Store Need One?", "Amazon Rufus: How Amazon's AI Shopping Assistant Picks Products", "Magento SEO: An Adobe Commerce Guide for Catalog Teams", "WooCommerce SEO: The Catalog Guide", "Faceted Navigation SEO: Filters, Crawl Budget and Indexable Facets", "Google Conversational Attributes and AI Performance Insights", and the comparisons "Best AI Visibility Tools for Ecommerce Brands (2026)", "Best Product Feed Management Tools for Google Ads and Facebook Ads (2026)", "Best AI Product Description Generators (2026)", "Best Shopify PIM in 2026: 7 Options Compared for Shopify Catalogs", "Akeneo, Salsify, Plytix: How AndromedAI Works With Your PIM". · observed · https://www.andromed.ai/blog · curl
- P3, the people building the company, 0 articles on the blog and the larger part of the founders' LinkedIn posts: the CEO's view of what AI will and will not do in shopping, the launches announced by founders (Creator, Optimizer), the round, the hires, the events. The blog's only people piece is "Who owns Agentic Commerce Optimization?", about the role inside the customer, and each article's bio. · observed · https://www.andromed.ai/blog · curl
- Three cornerstone guides sit above the articles: "Agentic Commerce: The Complete Guide for Brands and Retailers (2026)" (26 min), "GEO for Ecommerce: The Complete Guide to Generative Engine Optimization for Online Stores" (27 min), "Product Page SEO and Optimization: The Complete Guide to PDPs That Rank, Convert and Get Recommended by AI" (27 min); the home page lists five guides, adding "ChatGPT SEO for ecommerce" (17 min) and "Google Merchant Center" (28 min). · observed · https://www.andromed.ai/blog · curl

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Three subtopics per pillar, the angles that recur in the published material. Our grouping, not the company's.

- 1.1, AI traffic is already measurable. Angles from the posts: "+1,200% year-on-year traffic from AI assistants to retail sites" (Adobe Analytics, Q1 2026), "+90% higher conversion from AI visitors" (Adobe Analytics, September 2026), "In August 2025, shoppers coming from AI converted 9% worse than other visitors. By September 2026, they converted 90% better and generated 83% more revenue per visit." · said · https://www.linkedin.com/posts/alberto-barberis-403b00196_in-august-2025-shoppers-coming-from-ai-converted-activity-7525470955486208000-SVyM · exa
- 1.2, the platforms and protocols keep moving, and the page is what they read. Angles: Google UCP and OpenAI ACP, Claude product cards, Visa and OpenAI payments, Anthropic's open-source commerce agents, Amazon Rufus, ads inside AI chats. · observed · https://www.andromed.ai/blog · curl
- 1.3, nobody owns the catalog. Angles: "Five teams touch your catalog but none own agentic commerce optimization", five suppliers and five invoices on the home page, "248 unread messages about your catalog". · said · https://www.andromed.ai/blog/who-owns-agentic-commerce-optimization-nobody-yet-thats-the-real-bottleneck · curl
- 2.1, product data decides who AI recommends. Angles: attributes, GTIN, Google product category and product_type, Merchant Center conversational attributes, FAQ, llms.txt: "Your Google Shopping feed could be telling ChatGPT the wrong product category" (LinkedIn, 2026-10-23). · said · https://www.linkedin.com/company/andromedai/ · exa
- 2.2, ACO is SEO and GEO applied to each SKU. Angles: "SEO gets your product pages ranked. GEO gets your products named when a shopper asks ChatGPT or Google AI Mode what to buy.", AEO, faceted navigation, Magento and WooCommerce. · said · https://www.andromed.ai/blog/geo-vs-seo · curl
- 2.3, one partner instead of five suppliers, and a fair comparison of the alternatives. Angles: the comparison articles name Shopify Magic, Jasper, Copy.ai, Hypotenuse AI, Describely, Akeneo, Salsify, Plytix, Profound, Peec AI, Semrush, Ahrefs, Otterly.AI, Channable, DataFeedWatch, Feedonomics and Productsup, then show how AndromedAI connects; the case studies give "+46.9% units sold" and "+1,800% clicks from AI chats". · observed · https://www.andromed.ai/blog · curl
- 3.1, the founder's read on what AI does in shopping. Angles: trust and human approval of payments, the merchant losing the customer relationship in an autonomous checkout, "the biggest transformation in eCommerce history". · said · https://www.linkedin.com/feed/update/urn:li:activity:7462392880775581697 · exa
- 3.2, building the company and the category. Angles: leaving Google "to build the future with AndromedAI" (as reshared 2025-03-12), the 1.1 million euro round and its investors, Creator and Optimizer launches, the hiring of the Head of Sales (2026-07-20), the careers line "A category in the making". · said · https://www.andromed.ai/careers · curl
- 3.3, in the room with customers and partners. Angles: Forum Retail in Milan on 2026-11-11 and 2026-11-12 ("Come by with your website"), Netcomm Forum, We Make Future, Google Startup Day in Dublin, the Highstreet.io partnership of 2026-11-10. · said · https://www.linkedin.com/company/andromedai/ · exa

Not found: a series name on any surface. Posts do not carry a recurring label; the blog has post types (Analysis, News, Comparison, Explainer, Guide).

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

### What each post and article asks at the end
- Every one of the 29 blog articles ends with the same panel: "Free AI Readiness Audit. Find out what AI agents can't read on your product pages. Send us 3 product URLs. We score them for AI agents, show what is missing and fix them, for free." with the button "Get your free audit" and a second button "Book a demo". · said · https://www.andromed.ai/blog/ad-formats-in-ai-chat-a-cross-platform-breakdown-of-google-chatgpt-copilot · curl
- The 15 articles of 2026-10-11 repeat the ask at the top, under the description: "Get your free AI Readiness Audit" and "Book a demo". The announcements repeat both asks, and the funding announcement ends with "Get your free audit. Or book a demo". · said · https://www.andromed.ai/blog/aeo-vs-seo-vs-geo · curl
- The blog index's own panel: "Find out what AI agents can't read on your product pages. Send us 3 product URLs. We score them for ChatGPT, Gemini and Google AI Mode, show what is missing and send them back fixed." with three deliverables: "AI Readiness Score for each page", "Missing attributes, keywords and shopper intents", "The optimized pages, ready to publish". · said · https://www.andromed.ai/blog · curl
- The case study ends with an FAQ, a next case study link ("Bomboogie: +1,800% Clicks from AI Chats. The Framework for AI Shopping Optimization") and the footer asks "Book a demo" and "Get a Free Catalog Audit". · said · https://www.andromed.ai/case-studies/semprefarmacia-469-more-sales-85-less-time-the-math-behind-ai-catalog-optimization · curl
- The home page asks, in order, "Request your AI Visibility Assessment" (hero), "See all customer stories", "Read the case study", "Explore the Resource Center", "Read the blog", "All tools", and ends with "Send 3 product URLs, get them scored and fixed." · said · https://www.andromed.ai/ · curl
- The CEO's LinkedIn posts send the reader to the first comment, which holds the link: "Link in the first comment 👇" and "Full breakdown in the first comment 👇"; the Optimizer launch post asks "Vuoi vedere Optimizer in azione direttamente sul tuo catalogo? Richiedi una demo a questo link". · said · https://www.linkedin.com/posts/alberto-barberis-403b00196_most-agentic-commerce-is-still-a-conversation-activity-7522937189505298432-iMbv · exa
- The company LinkedIn event posts ask the reader to visit a stand: "We're showing brands and retailers how to check if their product catalogs are optimized for GEO and Agentic Commerce. Come by with your website". · said · https://www.linkedin.com/posts/andromedai_activity-7526268502479953921-Mm9w · exa
- A question closes some posts: "Is anyone auditing for that yet, or is it still a 2027 problem?" (Head of Sales) and "The question is: is your product catalog ready?" (CEO). · said · https://www.linkedin.com/posts/lorenzolato_agentic-commerce-is-the-shift-from-people-activity-7502994998217469952-aFdC · exa
- The Creator launch post ends "Ready to create?". · said · https://it.linkedin.com/posts/stefanoorlando_oggi-%C3%A8-un-giorno-importante-per-noi-lanciamo-activity-7395003807035846656-2q7g · exa

### What the company gives away
- A free AI Readiness Audit: send 3 product URLs, they are scored and sent back fixed. · said · https://www.andromed.ai/blog · curl
- The free tools: "AI Readiness Score: Free Check for Your Product Pages", "Product Page Checklist for AI Readiness: 46 Checks", "Google Merchant Center Requirements Checklist (2026)", "Product Description Templates by Category (Free)", a product description generator, an ROI calculator and a glossary of 60 terms ("Agentic Commerce Glossary: 60 Terms Explained"). · observed · https://www.andromed.ai/ · curl
- The five cornerstone guides and 29 articles are free to read; the 15 evergreen articles end with sources. · observed · https://www.andromed.ai/blog · curl
- A free AI Visibility Assessment, shown as sample data: "8th of 16 brands, cited in 17 of 338 AI answers". · said · https://www.andromed.ai/ · curl
- No gated download (no form before the content) was seen on any blog page. · observed · https://www.andromed.ai/blog/aeo-vs-seo-vs-geo · curl

### Rhythm
- The 29 articles by date: 2025-05-01 (1), 2026-06-16, 2026-06-23, 2026-06-30, 2026-07-02, 2026-07-09, 2026-07-15, 2026-07-21, 2026-07-31, 2026-09-03, 2026-09-08, 2026-09-17 (11 in 2026 before October, about one a week from mid June to late July, then monthly), 2026-10-11 (15 articles and 3 guides on the same day), 2026-11-08 and 2026-11-25. There is no article between 2025-05-01 and 2026-06-16. · observed · https://www.andromed.ai/blog · curl
- The company LinkedIn page posts at a rate of about one entry every one to three days in the 31 days before the fetch (22 entries from 2026-10-20 to 2026-11-20), nearly all reshares of the CEO's and the team's posts. · reported · https://www.linkedin.com/company/andromedai/ · exa
- The CEO's own posts read are spaced weeks apart (2026-01-13, 2026-01-23, 2026-03-26, 2026-04-28, 2026-05-19, 2026-05-28, 2026-06-03, 2026-06-24, 2026-07-14, 2026-09-08, 2026-11-02, 2026-11-09), so cadence is not fixed; this is a sample of what the search returned, not a full feed. · reported · https://www.linkedin.com/in/alberto-barberis-403b00196 · exa
- Nothing looks like a named series; the Black Friday week-by-week plan is a one-off ("week one starts today", 2026-11-09). · said · https://www.linkedin.com/posts/alberto-barberis-403b00196_in-august-2025-shoppers-coming-from-ai-converted-activity-7525470955486208000-SVyM · exa

Not found: ad copy from the Meta or LinkedIn ad libraries (none read in this run), a newsletter name other than the "Retail Ipermediato" issue the CEO co-wrote (2026-11-02), a press kit, and the Italian blog (the Italian site links the English articles).

## Conflicts
- Headquarters: "Milan | Italy | HQ" (https://www.andromed.ai/) against "Headquarters: Dublin, Dublin, Ireland" (https://www.linkedin.com/company/andromedai/).
- Size of the team: "15 specialists" and "6 AI agents" (https://www.andromed.ai/) against "AndromedAI employs 14 people" (https://www.linkedin.com/company/andromedai/).
- Catalogs served: "Over 500 catalogs optimized for Agentic Commerce, Search and Shopping." (https://www.andromed.ai/about) against "over 100 catalog optimization projects" (https://www.andromed.ai/announcements/andromedai-raises-1-1m-for-agentic-commerce-optimization), the dates being 2026 and 2025.
- Product pages optimized: "1M+ product pages created or optimized" (https://www.andromed.ai/) against "oltre 140.000 pagine prodotto" (https://it.linkedin.com/posts/alberto-barberis-403b00196_oggi-lanciamo-%F0%9D%97%A2%F0%9D%97%BD%F0%9D%98%81%F0%9D%97%B6%F0%9D%97%BA%F0%9D%97%B6%F0%9D%98%87%F0%9D%97%B2%F0%9D%97%BF-la-nuova-activity-7454782742157942784-RpLs, 2026-04-28).
- Brand text colour: the scraper's "#565559" (https://www.andromed.ai/ via firecrawl) against a stylesheet where #565559 appears zero times and #16151a is the ink colour (92 uses).
- Heading face: Space Grotesk on the home h1 (https://www.andromed.ai/ via curl) against General Sans reported as the heading on /solutions/brands (firecrawl), while the stylesheet of that page counts Space Grotesk 275 times and General Sans 46.
- Platform headline: "The growth platform for Agentic Commerce" (https://www.andromed.ai/platform) against "La piattaforma AI che porta i tuoi prodotti nell'Agentic Commerce." (https://www.andromed.ai/it/platform).
- Funding round: "Seed (2025-09-01): EUR 1.1M" and "Pre seed (2025-10-29): USD 1.3M" (https://www.linkedin.com/company/andromedai/, reported) against "closed a €1.1M funding round" and a co-founder's "€1.1M di pre-seed round" (https://www.andromed.ai/announcements/andromedai-raises-1-1m-for-agentic-commerce-optimization and https://it.linkedin.com/posts/francesco-burelli-08b25294_andromedai-ha-chiuso-%F0%9D%9F%AD%F0%9D%9F%AD%F0%9D%97%A0-di-pre-seed-activity-7379131977041448960-mf_p), so the round is called a seed and a pre-seed.
- Founder count: four founders named on the site (Alberto Barberis, Francesco Burelli, Vairo Di Pasquale, Stefano Orlando) against three key executives on LinkedIn (Alberto Barberis, Stefano Orlando, Francesco Burelli).

## Outside the checklist
- The product is organized in a flow "Assess, Audit, Create and optimize, Sell everywhere", with named agents (Attribute, Keyword, Writing, Localization, Guardrail, Feed) and "70+ languages". · said · https://www.andromed.ai/ · company, positioning
- Named customer proof: Semprefarmacia (+46.9% units sold, +158.7% organic clicks, 483 hours saved over 2,000 product pages), Bomboogie (+1,800% clicks from AI chats), Matassa (a drop in catalog content cost, first ChatGPT sales within a week), Instal, LaBelle Perfumes (ROAS on Google Ads), Cellularline, Pellizzari, EasyCoop, and a luxury brand (3 weeks instead of 5 months to bring a collection online in every language). · said · https://www.andromed.ai/ · audience, narrative
- Named testimonial authors with roles: Nicola Pellegrino, CEO of Semprefarmacia.it; Gianluca Crosetti, eCommerce Manager of Cellularline; Alberto Simionato, eCommerce Manager of Pellizzari; Patrick Posa, eCommerce Manager of EasyCoop. · said · https://www.andromed.ai/ · audience
- The buyer segments the site targets: brands, retailers, agencies and partners (white-label), and five industries: Fashion and Luxury, Jewelry and Accessories, Beauty and Pharma, Home and Garden, Food and Beverages. · said · https://www.andromed.ai/solutions/brands · audience
- The partner program for agencies: "Add AI readiness audits and catalog optimization to your services." with a workspace mock-up of five clients and 18,900 products optimized. · said · https://www.andromed.ai/solutions/agencies-partners · audience, company
- Open roles listed on the careers page (UK Sales Lead, US Sales Lead, Head of Growth, CFO, Senior AI Engineer, Customer Success Leads, Measurement and Attribution Consultant, two Business Development Representatives, AI Agent Specialist intern), and a hiring process "Meet the team, Meet the CEO, Hiring committee". · said · https://www.andromed.ai/careers · company
- Funding: a 1.1 million euro round led by The TechShop with CDP Venture Capital's Digital Transition Fund, Club degli Investitori and Nana Bianca. · said · https://www.andromed.ai/announcements/andromedai-raises-1-1m-for-agentic-commerce-optimization · company
- A partnership with Highstreet.io for fashion and luxury catalogs, announced 2026-11-10. · said · https://www.andromed.ai/announcements/highstreet-andromedai-partnership · company
- The About page states four markets: Italy, UK, Ireland and the US, with offices in Milan, San Francisco, London and Dublin, and a listing on the Google Cloud Partner Finder. · said · https://www.andromed.ai/about · company
- Pages in the sitemap that this run did not read: /1mm-investment, /catalog-audit, /ai-audit, /roi-calculator, /enterprise, /integrations, /resources/understand-andromedai (credits, markets, support plans, AI agents), /how-andromedai-works/* (content cost and time, ads performance, organic growth, agentic commerce), the five industry pages. · observed · https://www.andromed.ai/sitemap_en-US.xml · competitors, audience, narrative
- The quantified claims on the home page market section: "+1,200% year-on-year traffic from AI assistants to retail sites" (Adobe Analytics, Q1 2026), "+90% higher conversion from AI visitors than from other traffic" (Adobe Analytics, September 2026), "65% of ChatGPT product picks come from merchant feeds" (Profound, July to September 2026). · said · https://www.andromed.ai/ · narrative
- The site has a page "For AI assistants" and a /ai-instructions route. · observed · https://www.andromed.ai/ · company
- Web traffic of the site per a third-party profile: 11,021 monthly visits in November 2026, up from 5,124 in June 2026. · reported · https://www.linkedin.com/company/andromedai/ · audience
- The company LinkedIn follower count is 2,268 and co-founder Stefano Orlando's profile shows 5,185 followers; these stay in this file only. · reported · https://www.linkedin.com/company/andromedai/ · none

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.andromed.ai/ | curl | 762664 | yes |
| https://www.andromed.ai/it/ | curl | 765332 | yes |
| https://www.andromed.ai/ (branding) | firecrawl | 1 call | yes |
| https://www.andromed.ai/solutions/brands (branding) | firecrawl | 1 call | yes |
| https://www.andromed.ai/sitemap_en-US.xml | curl | 110 URLs | yes |
| https://www.andromed.ai/about and /it/about | curl | 454478, 455563 | yes |
| https://www.andromed.ai/blog | curl | 322066 | yes |
| 29 blog articles listed in the sitemap, each at https://www.andromed.ai/blog/{slug} | curl | about 10.8 million together | yes |
| https://www.andromed.ai/platform, /features, /why-andromedai, /customers, /careers, /how-andromedai-works, /solutions/brands, /solutions/retailers, /solutions/agencies-partners and their /it/ twins | curl | 20 pages | yes, except /it/how-andromedai-works (one line) |
| https://www.andromed.ai/announcements/andromedai-raises-1-1m-for-agentic-commerce-optimization | curl | 320409 | yes |
| https://www.andromed.ai/announcements/highstreet-andromedai-partnership | curl | 322703 | yes |
| https://www.andromed.ai/case-studies/semprefarmacia-469-more-sales-85-less-time-the-math-behind-ai-catalog-optimization | curl | 12457 body | yes |
| https://api.fontshare.com/v2/css?f[]=general-sans@400,500,600 | curl | 300 head | yes |
| /press, /brand, /brand-kit, /press-kit, /media, /brand-assets | curl | status only | 404 on all six |
| https://www.linkedin.com/company/andromedai/ | exa fetch, twice | 6000 and 20000 | yes |
| LinkedIn posts and profiles of Alberto Barberis, Stefano Orlando, Francesco Burelli, Lorenzo Lato and the company (17 URLs) | exa search, 3 calls | highlights | yes |
