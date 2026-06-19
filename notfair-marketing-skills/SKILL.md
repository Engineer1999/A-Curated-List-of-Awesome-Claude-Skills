---
name: notfair-marketing-skills
description: Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads, connecting to live data via Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP.
---

# NotFair Marketing Skills

A collection of open-source Claude Code skills for SEO and paid advertising workflows. NotFair connects Claude Code to live marketing data through Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP.

## When to Use This Skill

- Auditing a Google Ads account for wasted spend, keyword overlap, or bid inefficiencies
- Analyzing Meta (Facebook + Instagram) Ads for creative fatigue, audience overlap, or low ROAS
- Running SEO site analysis, keyword research, meta tag optimization, schema markup generation, or GEO optimization
- Generating content informed by live search data from Google Search Console and GA4

## What This Skill Does

1. **SEO**: Site analysis, keyword research, meta tags, schema markup, GEO (Generative Engine Optimization), and content writing — all grounded in live Search Console and GA4 data.
2. **Google Ads**: Account audits, wasted-spend detection, search-term cleanup, keyword and bid management via Google Ads MCP.
3. **Meta Ads**: ROAS analysis, creative fatigue detection, and audience overlap audits for Facebook and Instagram campaigns via Meta Ads MCP.

## How to Use

### Basic Usage

```
/notfair:seo-audit
```

```
/notfair:google-ads-audit
```

```
/notfair:meta-ads-audit
```

### Advanced Usage

```
/notfair:keyword-research Find high-intent, low-competition keywords for [topic]
```

```
/notfair:google-ads Find campaigns with high spend and zero conversions in the last 30 days
```

## Example

**User**: `/notfair:google-ads-audit`

**Output**:
```
Connecting to Google Ads MCP...
Scanning campaigns for wasted spend, keyword overlap, and quality score issues...
[Returns a prioritized list of findings with recommended actions]
```

## Tips

- Connect the relevant MCPs (Google Ads MCP, Meta Ads MCP, Google Search Console MCP, Google Analytics (GA4) MCP) before running audits for live-data results
- Skills work independently — you can use only SEO, only Google Ads, or only Meta Ads
- Each skill folder contains focused sub-skills for granular control

## Common Use Cases

- Weekly PPC account health checks
- Pre-launch SEO audits and content gap analysis
- Meta Ads creative refresh decisions based on fatigue signals
- GEO optimization to improve visibility in AI-generated answers

**Repository:** [nowork-studio/NotFair](https://github.com/nowork-studio/NotFair)
