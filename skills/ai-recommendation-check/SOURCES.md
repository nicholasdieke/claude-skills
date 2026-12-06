# What this skill is based on

Checked 29 November 2026, with Claude doing the reading. AI search changes quickly, so treat anything old with care.

## What held up

| Step in the skill | Based on | How strong |
|---|---|---|
| Search bots and training bots are separate | OpenAI, Anthropic, Perplexity crawler pages | Official |
| Google needs indexing and snippets, not llms.txt, special markup or chunking | Google Search Central guide | Official, Google only |
| Check Search Console and Bing AI Performance | Google, Microsoft | Official |
| Run each question many times, don't report rank | SparkToro, 2,961 runs | One non-peer-reviewed test, co-run with a tracking-tool founder |
| Outside mentions matter | Ahrefs, 75,000 brands; Chen et al. 2025 preprint | Association, not proof. Ahrefs sells SEO tools |
| Match pages to buyer questions | Chen and Koudas 2026 preprint | Association within websites, not peer reviewed |
| Schema alone is unlikely to add citations | Ahrefs test on 1,885 already-cited pages | Controlled comparison, vendor-run |
| Find which sources AI cites, then work on those | Methods from Profound, Scrunch, AirOps, The Prompting Company | Common practice, vendors' own advice, not independently proven |
| Use real buyer wording, keep brand questions separate | Open-source tools (Prompting Company, AirOps) | Good practice, not tested |

## What is disputed or weak

- The best-known study (GEO, KDD 2024) found quotes, statistics and cited sources raised visibility, in a 2023 test engine. A 2026 preprint found those changes moved citations on none of ten newer engine families.
- How much comes from your own website: figures range from about 13% (AirOps) to about 57% company-owned (Profound, as summarised by iPullRank). Definitions differ.
- Freshness, word count and FAQ percentages mostly come from companies selling tools.
- Granola's growth is one agency's own case study with no comparison group.

## Everything read

### Official guidance
- [Google: optimizing for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [OpenAI: crawlers](https://developers.openai.com/api/docs/bots) and [ChatGPT search help](https://help.openai.com/en/articles/9237897-chatgpt-search)
- [Anthropic: crawlers](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
- [Perplexity: crawlers](https://docs.perplexity.ai/guides/bots)
- [Microsoft Bing: AI Performance](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview)

### Research papers
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) (part read)
- [Scoring Without the Engine](https://arxiv.org/abs/2609.07559) (part read; authors list a company, TW3 Partners)
- [What Drives AI Citations?](https://arxiv.org/abs/2610.15033) (part read)
- [How to Dominate AI Search](https://arxiv.org/abs/2509.08919) (summary only)
- [Cited Web Sources in LLM Answers about Brands](https://arxiv.org/abs/2606.25787) (summary only)
- [GEO at Scale](https://arxiv.org/abs/2606.20065) (summary only; author works at an AI visibility platform, Ranqo)

### Data studies
- [SparkToro: AI recommendation lists are inconsistent](https://sparktoro.com/blog/new-research-ais-are-highly-inconsistent-when-recommending-brands-or-products-marketers-should-take-care-when-tracking-ai-visibility/)
- Ahrefs: [brand visibility factors](https://ahrefs.com/blog/ai-overview-brand-correlation/) and [schema test](https://ahrefs.com/blog/schema-ai-citations/)

### AI search companies (they sell tools)
- [Profound](https://www.tryprofound.com/resources/articles/how-to-rank-in-chatgpt)
- Scrunch: [guide](https://scrunch.com/resources/guides/guide-to-boosting-brand-presence-in-ai-search/), [citation questions](https://scrunch.com/blog/ai-search-citation-questions-answered)
- AirOps: [visibility playbook](https://www.airops.com/blog/ai-visibility-playbook), [strategy playbook](https://www.airops.com/research/geo-strategy-playbook)
- [AthenaHQ](https://www.athenahq.ai/blog/generative-engine-optimization-the-future-of-search-success) (2025)
- [The Prompting Company](https://promptingcompany.com/blog/how-generative-engine-optimization-works-michelle-marcelline-of-the-prompting-company)

### Agencies (they sell services)
- Seer Interactive: [AI Overviews study](https://www.seerinteractive.com/insights/what-it-takes-to-rank-in-googles-ai-overviews-in-2026-is-not-what-you-think), [branded answers](https://www.seerinteractive.com/insights/how-to-optimize-your-website-for-branded-ai-chat-results)
- [Discovered Labs: Granola](https://discoveredlabs.com/case-studies/granola)
- [iPullRank: statistics roundup](https://ipullrank.com/ai-search-manual/ai-search-statistics-trends) (part read)
- [StackedGTM with GTM Strategist: offsite playbook](https://knowledge.gtmstrategist.com/p/offsite-aeo-playbook)

### Free open-source tools (skill files read)
- [Auriti-Labs/geo-optimizer-skill](https://github.com/Auriti-Labs/geo-optimizer-skill)
- [onvoyage-ai/gtm-engineer-skills](https://github.com/onvoyage-ai/gtm-engineer-skills)
- [angeo-dev/skills](https://github.com/angeo-dev/skills)
- [airopshq/airops-plugin](https://github.com/airopshq/airops-plugin)
- [promptingcompany/agent-skills](https://github.com/promptingcompany/agent-skills)
- [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)
- [leopard627/fire-your-seo-agency](https://github.com/leopard627/fire-your-seo-agency)
