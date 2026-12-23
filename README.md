# Hi, I'm Adeel Sohail 👋

**SEO Engineer · Technical SEO · GEO / AEO · Claude Code workflows**
Karachi, Pakistan · 15+ years in SEO (since 2010)

I find what holds a site back in Google and AI search, fix it, and then show the result in Search Console and GA4 data. These days most of that work runs through Claude Code: pulling data, auditing at scale, drafting fixes and checking the output against the source.

---

### 📈 Results

- **$497K organic search revenue** for a US e-commerce brand in 2025 (October up 133% YoY)
- **$305K organic search revenue** for a second US e-commerce brand in 2025 (Q1 up 60% on Q4 2024)
- **74.9% of revenue from AI assistant referrals and organic search** for a fragrance e-commerce brand (Aug–Nov 2026), through GEO / AEO
- **89.8K clicks from 558K impressions at a 16.08% CTR** for one client (Jan–Sep 2026, Search Console)

### 🛠️ What I work on

| Area | Focus |
|---|---|
| **Technical SEO** | Crawling and indexing, sitemaps, robots.txt, canonicals, redirects, structured data, Core Web Vitals |
| **GEO / AEO** | Getting pages read and cited by ChatGPT, Gemini, Perplexity and Google AI Overviews: content structure, FAQs, schema, AI crawler access |
| **AI-assisted SEO** | Claude Code skills and MCP workflows for Search Console analysis, audits, content briefs and reporting |
| **On-page and content** | Keyword research, content gaps, internal linking, e-commerce and local SEO |

### 🤖 How I use Claude

- **[Search Console review workflow](https://github.com/iadeelsohail-maker/claude-gsc-review-workflow):** a Claude Code skill that turns a GSC export into a verdict and 2–4 actions (testing-phase pages, near-page-1 long tail, content gaps, noise to ignore), plus a verifier script that re-checks every number in the report against the raw export
- **Content pipeline skill:** research → outline → publish-ready HTML, following one content plan
- **GSC MCP connection:** queries live Search Console data inside Claude for audits and reports

Every output gets checked before it ships: code does the arithmetic, numbers are matched back to the original GSC or GA4 data, and claims are checked against the live page.

### 🔍 How I audit for AI search (GEO / AEO)

1. **Can every crawler read it?** Content in the server HTML, not only after JavaScript. Search bots (OAI-SearchBot, Claude-SearchBot, PerplexityBot) allowed, and treated separately from training bots.
2. **Does the page answer the question?** Question headings, a short answer that makes sense when quoted alone, facts in tables, a one-line definition near the top.
3. **Can it be trusted?** A named author with credentials, a visible update date that matches the schema, sources linked.
4. **Measure, then enforce.** Score before and after, and add the rule to CI so it can't quietly break.

I run these audits in Claude Code with open-source SEO skills (such as the GEO checklist in [claude-seo](https://github.com/AgriciDaniel/claude-seo)) plus my own workflows. I follow Google's position that optimizing for AI search is still SEO, so no llms.txt hype and no writing for word counts. Example: [GEO/AEO audit PR](https://github.com/iadeelsohail-maker/seo-engineering-demo/pull/8), readiness score 51 → 78/100.

### 🧰 Tools

`Google Search Console` `GA4` `Screaming Frog` `Semrush` `Ahrefs` `Claude Code` `MCP` `Git / GitHub` `WordPress` `Shopify` `Next.js`

### 📂 On this profile

- **[seo-engineering-demo](https://github.com/iadeelsohail-maker/seo-engineering-demo):** 7 technical SEO fixes shipped as [pull requests](https://github.com/iadeelsohail-maker/seo-engineering-demo/pulls?q=is%3Apr) on a Next.js site: meta, headings, server-side rendering for AI crawlers, sitemap and robots.txt, 301 redirects and canonicals, JSON-LD schema, and an automated SEO check in GitHub Actions. Then a GEO/AEO audit and fixes (PR #8)
- **[claude-gsc-review-workflow](https://github.com/iadeelsohail-maker/claude-gsc-review-workflow):** the Search Console review skill above, with its verifier and tests

---

📫 [LinkedIn](https://www.linkedin.com/in/iadeelsohail) · [iadeelsohail.com](https://www.iadeelsohail.com)
