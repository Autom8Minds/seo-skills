# SEO Skills for Claude Code

This repository contains **7 complementary Claude Code skills** that teach AI assistants how to perform comprehensive SEO analysis, optimization, and strategy using the **seo-mcp** MCP server.

## The 7 Skills

1. **seo-on-page-optimization** — Meta tags, title tags, headings, content optimization, image SEO, internal linking, URL structure
2. **seo-technical-audit** — Crawlability, indexing, Core Web Vitals, page speed, mobile, HTTPS, robots.txt, sitemaps, redirects
3. **seo-content-strategy** — Keyword research, content clusters, search intent, E-E-A-T, content briefs, gap analysis
4. **seo-schema-structured-data** — JSON-LD, Schema.org types, Google rich results, validation rules
5. **seo-off-page-backlinks** — Backlink analysis, domain authority, link building, toxic links, anchor text, competitor gaps
6. **seo-local-seo** — Google Business Profile, NAP consistency, citations, local keywords, reviews, multi-location
7. **seo-mcp-tools-expert** (HIGHEST PRIORITY) — How to use all seo-mcp tools effectively, workflows, parameter formats

## Available MCP Tools

### Page Analysis (always available)
- `analyze_page` — Comprehensive on-page SEO analysis with scoring
- `analyze_headings` — Heading structure validation
- `analyze_images` — Image alt text, size, format audit
- `analyze_internal_links` — Link mapping, anchor text, broken links
- `extract_schema` — Structured data extraction + validation
- `analyze_robots_txt` — robots.txt parsing and analysis
- `analyze_sitemap` — XML sitemap validation

### Performance (free, optional API key)
- `check_core_web_vitals` — LCP, INP, CLS + Lighthouse scores
- `check_mobile_friendly` — Mobile usability evaluation

### Research (requires DataForSEO/Moz API key)
- `research_keywords` — Search volume, difficulty, related keywords
- `analyze_serp` — SERP features, top results
- `analyze_backlinks` — Backlink profile, referring domains
- `analyze_domain_authority` — DA/DR metrics

### Google Search Console (requires OAuth2)
- `gsc_performance` — Clicks, impressions, CTR, position
- `gsc_index_coverage` — Index status, errors
- `gsc_sitemaps` — Sitemap submission status

### Generation (always available)
- `generate_schema` — Create JSON-LD markup
- `generate_robots_txt` — Create robots.txt
- `generate_meta_suggestions` — Suggest improved meta tags

### System
- `seo_tools_documentation` — Tool docs and quick reference

## Critical Patterns

- **Most common workflow:** `analyze_page` → drill down with specific tools → `generate_meta_suggestions`
- **Always start with:** `analyze_page` for any URL analysis
- **Performance testing:** Always test mobile first (mobile-first indexing)
- **Schema workflow:** `extract_schema` → `generate_schema` → `extract_schema` (verify)

## Skill Activation

Skills activate automatically based on user queries:
- Asking about meta tags → `seo-on-page-optimization`
- Asking about page speed → `seo-technical-audit`
- Asking about keywords → `seo-content-strategy`
- Asking about JSON-LD → `seo-schema-structured-data`
- Asking about backlinks → `seo-off-page-backlinks`
- Asking about local SEO → `seo-local-seo`
- Asking about tools → `seo-mcp-tools-expert`
