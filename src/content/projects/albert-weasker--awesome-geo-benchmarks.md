---
title: "Albert-Weasker/awesome-geo-benchmarks"
owner: "Albert-Weasker"
name: "awesome-geo-benchmarks"
fullName: "Albert-Weasker/awesome-geo-benchmarks"
description: "Open AI visibility benchmark dataset: 55 SaaS & AI brands, 1,540 ChatGPT/Perplexity answers, 10,867 cited URLs (JSON/CSV) + GEO platform matrix"
sourceUrl: "https://github.com/Albert-Weasker/awesome-geo-benchmarks"
stars: 327
forks: 48
language: "未知"
topics: ["ai-search", "ai-visibility", "benchmarks", "dataset", "generative-engine-optimization", "geo", "llm-evaluation", "seo"]
license: "NOASSERTION"
homepage: "https://niubigeo.ai/research"
defaultBranch: "main"
snapshotDate: "2026-12-26"
pushedAt: "2026-12-25T07:39:46Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

**English** · 简体中文

# Awesome GEO & AI Visibility Benchmarks (`v2026.12.3`)

55 SaaS and AI brands tested across ChatGPT and Perplexity: 1,540 live AI answers, 10,867 cited external web pages, and 4.2x more cited links promoting competitors than the brand itself (6,632 rival vs. 1,583 own, audited December 2026).

Data Downloads: `benchmarks.json` · `benchmarks.csv` · `top-cited-domains.csv` · `category-summary.csv` · Full Reports: [niubigeo.ai/research](https://niubigeo.ai/research?utm_source=github&utm_medium=awesome_geo_top)


  
    
      
      
    
  


---

## Top 20 Websites Cited Most by ChatGPT & Perplexity

Full domain dataset in `data/top-cited-domains.csv`.

| # | Website | Site Type | Citations | Brands | Categories | Pushing Competitors % |
| :---: | :--- | :--- | ---: | ---: | ---: | ---: |
| `01` | `dev.to` | Developer Community | **115** | 15 | 6 | 95% |
| `02` | `g2.com` | B2B Review Directory | **109** | 16 | 7 | 84% |
| `03` | `larksuite.com` | Vendor Comparison Hub | **64** | 8 | 2 | 92% |
| `04` | `github.com` | Open-Source Ecosystem | **62** | 9 | 5 | 44% |
| `05` | `zapier.com` | SaaS Editorial Roundups | **59** | 11 | 5 | 93% |
| `06` | `thedigitalprojectmanager.com` | Vertical Review Media | **38** | 6 | 2 | 74% |
| `07` | `rankite.com` | SaaS Comparison Site | **35** | 6 | 4 | 86% |
| `08` | `aws.amazon.com` | Cloud & Official Docs | **34** | 6 | 2 | 88% |
| `09` | `ones.com` | Vendor Comparison Hub | **34** | 3 | 3 | 100% |
| `10` | `fitsmallbusiness.com` | SMB Review Media | **29** | 3 | 2 | 100% |
| `11` | `msn.com` | News & Business Portal | **27** | 3 | 2 | 100% |
| `12` | `spacelift.io` | Technical Vendor Blog | **27** | 1 | 1 | 100% |
| `13` | `capterra.com` | B2B Review Directory | **25** | 4 | 3 | 84% |
| `14` | `goodday.work` | Vendor Comparison Hub | **24** | 4 | 1 | 79% |
| `15` | `monday.com` | Vendor Comparison Hub | **23** | 3 | 3 | 100% |
| `16` | `arxiv.org` | Preprint Research Archive | **22** | 2 | 2 | 100% |
| `17` | `guideflow.com` | Vendor Roundup Blog | **20** | 5 | 2 | 100% |
| `18` | `toolnimba.com` | AI Tool Directory | **19** | 3 | 3 | 100% |
| `19` | `hostinger.com` | Web Hosting Editorial | **18** | 4 | 3 | 100% |
| `20` | `f6s.com` | Startup Directory | **17** | 3 | 2 | 41% |

---

## Same Brand, Different Winner: ChatGPT vs. Perplexity

Brands showing at least a 25% gap between ChatGPT and Perplexity on identical unbranded buyer prompts.


  
    
      
      = 25% gap">
    
  


| Brand | Metric | ChatGPT | Perplexity | Gap |
| :--- | :--- | ---: | ---: | :--- |
| **OpenAI ChatGPT** | Mention % | 100% | 47% | **ChatGPT +53% higher** |
| **Salesforce** | Mention % | 93% | 57% | **ChatGPT +36% higher** |
| **WooCommerce** | #1 Pick % | 71% | 43% | **ChatGPT +28% higher** |
| **Asana** | #1 Pick % | 40% | 14% | **ChatGPT +26% higher** |
| **Stripe** | #1 Pick % | 39% | 64% | **Perplexity +25% higher** |
| **Peec AI** | Mention % | 58% | 85% | **Perplexity +27% higher** |
| **Figma** | #1 Pick % | 36% | 64% | **Perplexity +28% higher** |
| **Miro** | #1 Pick % | 36% | 64% | **Perplexity +28% higher** |
| **Shopify** | #1 Pick % | 39% | 69% | **Perplexity +30% higher** |
| **Webflow** | #1 Pick % | 39% | 69% | **Perplexity +30% higher** |
| **Writesonic** | Mention % | 20% | 53% | **Perplexity +33% higher** |
| **Otterly.AI** | #1 Pick % | 21% | 57% | **Perplexity +36% higher** |
| **AthenaHQ** | Mention % | 20% | 57% | **Perplexity +37% higher** |
| **Canva** | #1 Pick % | 20% | 60% | **Perplexity +40% higher** |

---

## 55-Brand Benchmark Index (9 Categories · 10,867 Cited Web Pages)

### GEO Tools (7 Brands · 1,485 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/geo-tools?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Profound** (`tryprofound.com`) | 80% · 47% #1 | 87% · 53% #1 | 27 own : 156 rival (221 total) | `metehan.ai`, `siftly.ai`, `g2.com` | [HTML](https://niubigeo.ai/research/geo-tools/profound-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/profound-ai-visibility.md) |
| **Peec AI** (`peec.ai`) | 58% · 50% #1 | 85% · 46% #1 | 1 own : 185 rival (186 total) | `writesonic.com`, `dev.to`, `geosoftwarerankings.com` | [HTML](https://niubigeo.ai/research/geo-tools/peec-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/peec-ai-visibility.md) |
| **Otterly.AI** (`otterly.ai`) | 57% · 21% #1 | 71% · 57% #1 | 57 own : 115 rival (222 total) | `rankite.com`, `dev.to`, `seomonitor.com` | [HTML](https://niubigeo.ai/research/geo-tools/otterly-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/otterly-ai-visibility.md) |
| **AthenaHQ** (`athenahq.ai`) | 20% · 7% #1 | 57% · 14% #1 | 2 own : 195 rival (219 total) | `dev.to`, `metehan.ai`, `yotpo.com` | [HTML](https://niubigeo.ai/research/geo-tools/athenahq-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/athenahq-ai-visibility.md) |
| **Writesonic** (`writesonic.com`) | 20% · 13% #1 | 53% · 7% #1 | 0 own : 193 rival (226 total) | `wordpress.com`, `dev.to`, `msn.com` | [HTML](https://niubigeo.ai/research/geo-tools/writesonic-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/writesonic-ai-visibility.md) |
| **Scrunch AI** (`scrunch.com`) | 27% · 7% #1 | 50% · 8% #1 | 14 own : 143 rival (162 total) | `github.com`, `pypi.org`, `aeo-rankings.com` | [HTML](https://niubigeo.ai/research/geo-tools/scrunch-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/scrunch-ai-visibility.md) |
| **Evertune** (`evertune.ai`) | 7% · 7% #1 | 21% · 0% #1 | 0 own : 156 rival (249 total) | `dev.to`, `arxiv.org`, `app.dealroom.co` | [HTML](https://niubigeo.ai/research/geo-tools/evertune-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/evertune-ai-visibility.md) |

### AI Models (6 Brands · 1,476 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/ai-models?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenAI ChatGPT** (`openai.com`) | 100% · 36% #1 | 47% · 33% #1 | 4 own : 126 rival (229 total) | `sobot.io`, `getmaxim.ai`, `aws.amazon.com` | [HTML](https://niubigeo.ai/research/ai-models/openai-chatgpt-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/openai-chatgpt-ai-visibility.md) |
| **Perplexity** (`perplexity.ai`) | 93% · 21% #1 | 86% · 36% #1 | 41 own : 169 rival (234 total) | `dev.to`, `msn.com`, `aisotools.com` | [HTML](https://niubigeo.ai/research/ai-models/perplexity-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/perplexity-ai-visibility.md) |
| **Grok** (`x.ai`) | 67% · 13% #1 | 60% · 27% #1 | 98 own : 151 rival (338 total) | `msn.com`, `arxiv.org`, `dev.to` | [HTML](https://niubigeo.ai/research/ai-models/grok-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/grok-ai-visibility.md) |
| **Google Gemini** (`gemini.google.com`) | 67% · 13% #1 | 60% · 13% #1 | 24 own : 98 rival (238 total) | `blog.google`, `monday.com`, `ibm.com` | [HTML](https://niubigeo.ai/research/ai-models/google-gemini-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/google-gemini-ai-visibility.md) |
| **Claude** (`anthropic.com`) | 60% · 7% #1 | 47% · 7% #1 | 3 own : 136 rival (218 total) | `getmaxim.ai`, `digitalocean.com`, `aws.amazon.com` | [HTML](https://niubigeo.ai/research/ai-models/claude-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/claude-ai-visibility.md) |
| **DeepSeek** (`deepseek.com`) | 27% · 7% #1 | 33% · 0% #1 | 27 own : 89 rival (219 total) | `exa.ai`, `developer.baidu.com`, `alibabacloud.com` | [HTML](https://niubigeo.ai/research/ai-models/deepseek-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/deepseek-ai-visibility.md) |

### CRM & Support (7 Brands · 1,268 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/crm?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Zendesk** (`zendesk.com`) | 100% · 46% #1 | 92% · 50% #1 | 30 own : 142 rival (172 total) | `ones.com`, `thecxlead.com`, `g2.com` | [HTML](https://niubigeo.ai/research/crm/zendesk-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/zendesk-ai-visibility.md) |
| **Salesforce** (`salesforce.com`) | 93% · 43% #1 | 57% · 21% #1 | 34 own : 101 rival (170 total) | `g2.com`, `zapier.com`, `larksuite.com` | [HTML](https://niubigeo.ai/research/crm/salesforce-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/salesforce-ai-visibility.md) |
| **Attio** (`attio.com`) | 80% · 27% #1 | 79% · 36% #1 | 23 own : 128 rival (200 total) | `app.dealroom.co`, `getdex.com`, `weekcrm.com` | [HTML](https://niubigeo.ai/research/crm/attio-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/attio-ai-visibility.md) |
| **HubSpot** (`hubspot.com`) | 71% · 36% #1 | 60% · 27% #1 | 39 own : 75 rival (187 total) | `g2.com`, `capterra.com`, `fitsmallbusiness.com` | [HTML](https://niubigeo.ai/research/crm/hubspot-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/hubspot-ai-visibility.md) |
| **Intercom** (`intercom.com`) | 93% · 29% #1 | 79% · 29% #1 | 23 own : 100 rival (187 total) | `usefini.com`, `getvero.com`, `f6s.com` | [HTML](https://niubigeo.ai/research/crm/intercom-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/intercom-ai-visibility.md) |
| **Zoho CRM** (`zoho.com`) | 47% · 20% #1 | 60% · 7% #1 | 27 own : 92 rival (184 total) | `g2.com`, `larksuite.com`, `linkedin.com` | [HTML](https://niubigeo.ai/research/crm/zoho-crm-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/zoho-crm-ai-visibility.md) |
| **Pipedrive** (`pipedrive.com`) | 47% · 13% #1 | 64% · 7% #1 | 22 own : 109 rival (168 total) | `fitsmallbusiness.com`, `g2.com`, `zdnet.com` | [HTML](https://niubigeo.ai/research/crm/pipedrive-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/pipedrive-ai-visibility.md) |

### SEO Tools (5 Brands · 1,069 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/seo-tools?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Screaming Frog** (`screamingfrog.co.uk`) | 100% · 33% #1 | 93% · 53% #1 | 79 own : 75 rival (223 total) | `dev.to`, `searchatlas.com`, `serpastra.com` | [HTML](https://niubigeo.ai/research/seo-tools/screaming-frog-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/screaming-frog-ai-visibility.md) |
| **Surfer SEO** (`surferseo.com`) | 57% · 36% #1 | 40% · 13% #1 | 29 own : 133 rival (201 total) | `wordpress.com`, `f6s.com`, `guideflow.com` | [HTML](https://niubigeo.ai/research/seo-tools/surfer-seo-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/surfer-seo-ai-visibility.md) |
| **Semrush** (`semrush.com`) | 77% · 31% #1 | 60% · 13% #1 | 18 own : 69 rival (205 total) | `rankite.com`, `toolnimba.com`, `zapier.com` | [HTML](https://niubigeo.ai/research/seo-tools/semrush-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/semrush-ai-visibility.md) |
| **Moz** (`moz.com`) | 50% · 8% #1 | 57% · 21% #1 | 42 own : 124 rival (218 total) | `g2.com`, `blog.hubspot.com`, `omr.com` | [HTML](https://niubigeo.ai/research/seo-tools/moz-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/moz-ai-visibility.md) |
| **Ahrefs** (`ahrefs.com`) | 100% · 9% #1 | 80% · 7% #1 | 21 own : 140 rival (222 total) | `rankite.com`, `zapier.com`, `f6s.com` | [HTML](https://niubigeo.ai/research/seo-tools/ahrefs-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/ahrefs-ai-visibility.md) |

### Developer Tools (8 Brands · 1,596 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/developer-tools?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cloudflare** (`cloudflare.com`) | 100% · 71% #1 | 100% · 79% #1 | 29 own : 181 rival (235 total) | `dev.to`, `cysoro.com`, `appgradeo.com` | [HTML](https://niubigeo.ai/research/developer-tools/cloudflare-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/cloudflare-ai-visibility.md) |
| **n8n** (`n8n.io`) | 93% · 40% #1 | 93% · 47% #1 | 98 own : 106 rival (261 total) | `github.com`, `ones.com`, `repocloud.io` | [HTML](https://niubigeo.ai/research/developer-tools/n8n-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/n8n-ai-visibility.md) |
| **Sentry** (`sentry.io`) | 100% · 31% #1 | 100% · 31% #1 | 30 own : 102 rival (139 total) | `dev.to`, `github.com`, `repocloud.io` | [HTML](https://niubigeo.ai/research/developer-tools/sentry-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/sentry-ai-visibility.md) |
| **Supabase** (`supabase.com`) | 80% · 33% #1 | 80% · 27% #1 | 50 own : 106 rival (204 total) | `dev.to`, `aws.amazon.com`, `clickhouse.com` | [HTML](https://niubigeo.ai/research/developer-tools/supabase-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/supabase-ai-visibility.md) |
| **Datadog** (`datadoghq.com`) | 100% · 20% #1 | 87% · 20% #1 | 12 own : 98 rival (137 total) | `g2.com`, `github.com`, `middleware.io` | [HTML](https://niubigeo.ai/research/developer-tools/datadog-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/datadog-ai-visibility.md) |
| **Cursor** (`cursor.com`) | 46% · 15% #1 | 53% · 20% #1 | 46 own : 147 rival (246 total) | `docs.github.com`, `nimbalyst.com`, `monday.com` | [HTML](https://niubigeo.ai/research/developer-tools/cursor-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/cursor-ai-visibility.md) |
| **Vercel** (`vercel.com`) | 46% · 15% #1 | 33% · 13% #1 | 19 own : 37 rival (184 total) | `spacelift.io`, `toolnimba.com`, `qovery.com` | [HTML](https://niubigeo.ai/research/developer-tools/vercel-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/vercel-ai-visibility.md) |
| **PostHog** (`posthog.com`) | 47% · 7% #1 | 47% · 20% #1 | 24 own : 86 rival (190 total) | `pug.sh`, `supergood.ai`, `spotsaas.com` | [HTML](https://niubigeo.ai/research/developer-tools/posthog-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/posthog-ai-visibility.md) |

### Project Management (6 Brands · 839 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/project-management?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Monday.com** (`monday.com`) | 93% · 33% #1 | 87% · 40% #1 | 12 own : 93 rival (137 total) | `thedigitalprojectmanager.com`, `goodday.work`, `larksuite.com` | [HTML](https://niubigeo.ai/research/project-management/monday-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/monday-ai-visibility.md) |
| **Jira** (`atlassian.com`) | 100% · 29% #1 | 92% · 39% #1 | 28 own : 55 rival (137 total) | `larksuite.com`, `builtin.com`, `zapier.com` | [HTML](https://niubigeo.ai/research/project-management/jira-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/jira-ai-visibility.md) |
| **Linear** (`linear.app`) | 67% · 33% #1 | 67% · 33% #1 | 1 own : 29 rival (55 total) | `monday.com`, `unthread.io`, `goodday.work` | [HTML](https://niubigeo.ai/research/project-management/linear-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/linear-ai-visibility.md) |
| **ClickUp** (`clickup.com`) | 64% · 21% #1 | 79% · 43% #1 | 62 own : 46 rival (140 total) | `g2.com`, `thedigitalprojectmanager.com`, `larksuite.com` | [HTML](https://niubigeo.ai/research/project-management/clickup-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/clickup-ai-visibility.md) |
| **Asana** (`asana.com`) | 80% · 40% #1 | 64% · 14% #1 | 2 own : 110 rival (186 total) | `ones.com`, `goodday.work`, `larksuite.com` | [HTML](https://niubigeo.ai/research/project-management/asana-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/asana-ai-visibility.md) |
| **Notion** (`notion.so`) | 67% · 0% #1 | 50% · 7% #1 | 2 own : 113 rival (184 total) | `larksuite.com`, `g2.com`, `getapp.com` | [HTML](https://niubigeo.ai/research/project-management/notion-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/notion-ai-visibility.md) |

### Marketing Tools (6 Brands · 1,188 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/marketing-tools?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Apollo.io** (`apollo.io`) | 100% · 57% #1 | 86% · 79% #1 | 30 own : 155 rival (189 total) | `chromewebstore.google.com`, `mojolin.com`, `marketbetter.ai` | [HTML](https://niubigeo.ai/research/marketing-tools/apollo-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/apollo-ai-visibility.md) |
| **Klaviyo** (`klaviyo.com`) | 87% · 40% #1 | 80% · 60% #1 | 37 own : 80 rival (161 total) | `hostinger.com`, `zapier.com`, `plivo.com` | [HTML](https://niubigeo.ai/research/marketing-tools/klaviyo-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/klaviyo-ai-visibility.md) |
| **Brevo** (`brevo.com`) | 80% · 27% #1 | 93% · 40% #1 | 23 own : 178 rival (226 total) | `capterra.com`, `hostinger.com`, `zapier.com` | [HTML](https://niubigeo.ai/research/marketing-tools/brevo-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/brevo-ai-visibility.md) |
| **ActiveCampaign** (`activecampaign.com`) | 57% · 7% #1 | 53% · 13% #1 | 27 own : 121 rival (212 total) | `zapier.com`, `g2.com`, `getvero.com` | [HTML](https://niubigeo.ai/research/marketing-tools/activecampaign-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/activecampaign-ai-visibility.md) |
| **Mailchimp** (`mailchimp.com`) | 36% · 0% #1 | 47% · 7% #1 | 17 own : 108 rival (223 total) | `maestra.io`, `insiderone.com`, `infobip.com` | [HTML](https://niubigeo.ai/research/marketing-tools/mailchimp-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/mailchimp-ai-visibility.md) |
| **Bazzly** (`bazzly.ai`) | 0% · 0% #1 | 0% · 0% #1 | 2 own : 124 rival (177 total) | `reddit.com`, `dev.to`, `business.reddit.com` | [HTML](https://niubigeo.ai/research/marketing-tools/bazzly-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/bazzly-ai-visibility.md) |

### Commerce & Payments (5 Brands · 917 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/ecommerce-payments?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WooCommerce** (`woocommerce.com`) | 100% · 71% #1 | 93% · 43% #1 | 39 own : 128 rival (201 total) | `github.com`, `wplegible.com`, `rankite.com` | [HTML](https://niubigeo.ai/research/ecommerce-payments/woocommerce-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/woocommerce-ai-visibility.md) |
| **Shopify** (`shopify.com`) | 100% · 39% #1 | 100% · 69% #1 | 44 own : 152 rival (213 total) | `ecomm.design`, `swell.is`, `fitsmallbusiness.com` | [HTML](https://niubigeo.ai/research/ecommerce-payments/shopify-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/shopify-ai-visibility.md) |
| **Stripe** (`stripe.com`) | 100% · 39% #1 | 93% · 64% #1 | 34 own : 121 rival (177 total) | `fungies.io`, `nerdwallet.com`, `github.com` | [HTML](https://niubigeo.ai/research/ecommerce-payments/stripe-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/stripe-ai-visibility.md) |
| **Paddle** (`paddle.com`) | 100% · 50% #1 | 93% · 50% #1 | 9 own : 106 rival (145 total) | `zamp.com`, `taxcloud.com`, `dev.to` | [HTML](https://niubigeo.ai/research/ecommerce-payments/paddle-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/paddle-ai-visibility.md) |
| **Adyen** (`adyen.com`) | 93% · 29% #1 | 93% · 43% #1 | 18 own : 107 rival (181 total) | `y.uno`, `gaugius.com`, `coinflow.cash` | [HTML](https://niubigeo.ai/research/ecommerce-payments/adyen-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/adyen-ai-visibility.md) |

### Design & Collaboration (5 Brands · 1,029 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/design-tools?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Webflow** (`webflow.com`) | 92% · 39% #1 | 100% · 69% #1 | 38 own : 153 rival (212 total) | `elementor.com`, `gaugius.com`, `designrush.com` | [HTML](https://niubigeo.ai/research/design-tools/webflow-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/webflow-ai-visibility.md) |
| **Figma** (`figma.com`) | 100% · 36% #1 | 100% · 64% #1 | 50 own : 159 rival (231 total) | `cpoclub.com`, `hedrick.io`, `productexplained.com` | [HTML](https://niubigeo.ai/research/design-tools/figma-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/figma-ai-visibility.md) |
| **Miro** (`miro.com`) | 93% · 36% #1 | 100% · 64% #1 | 48 own : 115 rival (163 total) | `g2.com`, `thedigitalprojectmanager.com`, `resolution.de` | [HTML](https://niubigeo.ai/research/design-tools/miro-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/miro-ai-visibility.md) |
| **Framer** (`framer.com`) | 87% · 53% #1 | 87% · 33% #1 | 22 own : 173 rival (206 total) | `fabric.so`, `vezadigital.com`, `moda.app` | [HTML](https://niubigeo.ai/research/design-tools/framer-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/framer-ai-visibility.md) |
| **Canva** (`canva.com`) | 100% · 20% #1 | 100% · 60% #1 | 45 own : 143 rival (217 total) | `aeolists.com`, `linkedin.com`, `prezent.ai` | [HTML](https://niubigeo.ai/research/design-tools/canva-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/canva-ai-visibility.md) |

---

## Dataset Files & CLI Reproducibility

| File / Rule | What It Contains |
| :--- | :--- |
| `data/benchmarks.json` & `data/benchmarks.csv` | Exact response counts, per-engine mention and #1 pick rates, cited web page totals, own vs. rival counts, and top cited websites for all 55 brands. |
| `data/top-cited-domains.csv` | Most-cited third-party websites ranked across all 55 brands, including how often each site pushes competitors. |
| `data/category-summary.csv` | Mean and median mention rate, #1 pick rate, and competitor citation share for each of the 9 categories. |
| Citation counting rule | Own-brand links + competitor-only links never exceed total cited web pages (pages mentioning both are never double-counted). |

Inspect 19 archived audits offline (no API keys required):

```bash
niubigeo ui
```

Run a live multi-engine check on a website or GitHub repository:

```bash
niubigeo diagnose https://yourdomain.com --json
niubigeo diagnose owner/repo --json
```

---

## GEO & AI Visibility Platforms (Technical Matrix)

| Platform | Architecture | AI Engines | URL Citation Split | Open-Source CLI / API | Real-Device Testing | Off-Page Execution | Published Entry Pricing (Dec 2026) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **[NiubiGEO](https://niubigeo.ai?utm_source=github&utm_medium=awesome_geo_matrix)** | Full-loop CLI/API + human testing + execution | 9 (Western + Asian AI) | Own vs. rival-only | Apache-2.0 CLI, Action, SDK, 66 `/v1/*` | 16 models, 12 languages, 7 regions | Modular & managed | `$0` Free · `$96/mo` Plus annual (`$129/mo`) · `$224/mo` Pro annual (`$299/mo`) · PAYG API |
| **[Profound](https://www.tryprofound.com)** | Enterprise governance & crawler telemetry | Western frontier + AIO | Yes | Enterprise tiers | No | Content agents | Custom enterprise |
| **[Peec AI](https://peec.ai)** | Agency & brand prompt tracker | ChatGPT, Perplexity, AIO (+ add-ons) | Yes | Limited / exports | No | No | From ~$95/mo (EUR 85/mo) |
| **[Otterly.AI](https://otterly.ai)** | SMB prompt tracker | ChatGPT, Perplexity, AIO, Copilot | Link tracking | Limited | No | No | From ~$29/mo |
| **[Evertune](https://www.evertune.ai)** | High-volume brand perception studies | Western base & search LLMs | Source influence | Enterprise | No | No | Custom enterprise |
| **[Scrunch AI](https://scrunch.com)** | Mid-market site & crawler readiness | Western LLMs + AI search | Yes | Enterprise / API | No | Site optimization | From ~$250/mo |
| **[AthenaHQ](https://www.athenahq.ai)** | On-page schema & technical fixes | Western LLMs + AI search | Yes | Platform workflows | No | On-page fixes | Mid-market / custom |
| **[Semrush AI Toolkit](https://www.semrush.com)** | SEO suite AI add-on | ChatGPT, AIO, Perplexity | Suite-level | Suite APIs | No | No | Base plan + paid add-on |
| **[Ahrefs Brand Radar](https://ahrefs.com/brand-radar)** | Web index & entity add-on | ChatGPT, Perplexity, Gemini, Copilot, AIO | Index + mentions | Suite APIs | No | No | Base plan + paid add-on |
| **[Writesonic](https://writesonic.com)** | Content generation + GEO add-on | Western AI engines | Content-linked | Limited | No | AI content | Self-serve tiers |

Head-to-head specs: [niubigeo.ai/compare](https://niubigeo.ai/compare?utm_source=github&utm_medium=awesome_geo_matrix) · [vs Profound](https://niubigeo.ai/compare/niubigeo-vs-profound?utm_source=github&utm_medium=awesome_geo_matrix) · [vs Peec AI & Otterly.AI](https://niubigeo.ai/compare/niubigeo-vs-peec-otterly?utm_source=github&utm_medium=awesome_geo_matrix) · [vs Semrush & Ahrefs](https://niubigeo.ai/compare/niubigeo-vs-semrush-ahrefs?utm_source=github&utm_medium=awesome_geo_matrix)

### Open-Source GEO Tools

- **NiubiGEO** (`Apache-2.0`, 11k+ stars): Single-binary CLI, GitHub Action, TypeScript SDK, offline 19-case workbench, and `SKILL.md` for websites and GitHub repos.
- **AI Product Bench**: Open AI product visibility benchmark suite.
- **GEO/AEO Tracker** (`MIT`): Local-first BYOK AI visibility dashboard.
- **Awesome Generative Engine Optimization**: GEO research papers, guides, and software index.
- **Awesome GEO**: Primary-source index of official search engine AI documentation.

---

Maintained by [NiubiGEO](https://niubigeo.ai?utm_source=github&utm_medium=awesome_geo_footer). Specs reflect December 2026 public documentation; PRs for dataset audits, pricing updates, and open-source tools are welcome (CONTRIBUTING.md).
