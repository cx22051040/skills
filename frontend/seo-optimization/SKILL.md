---
name: seo-optimization
description: Audit and improve website SEO for Google, Bing, Yandex, Baidu, and other major search engines. Use when Codex needs to research keywords, map search intent, optimize on-page or technical SEO, improve crawlability and indexation, review content quality and trust signals, plan internal linking, recommend structured data, hreflang, sitemap, robots, mobile performance, or produce a prioritized SEO action plan for websites, blogs, ecommerce stores, landing pages, and brand sites.
---

# SEO Optimization

Treat SEO as search-engine optimization, not browser optimization. Browsers expose search engines; rankings are decided by search systems such as Google, Bing, Yandex, and Baidu.

Start from user value, then make the site easy to crawl, understand, index, and trust. Do not optimize for keyword density targets or other folklore. Prefer current official guidance over old SEO checklists.

## Workflow

1. Identify the target market, language, and primary search engines.
2. Identify the site type: brand site, blog, ecommerce, SaaS, local business, documentation, or media.
3. Audit the current baseline before recommending changes.
4. Prioritize issues in this order unless the evidence suggests otherwise:
   - indexation and crawl blockers
   - search intent mismatch
   - thin or untrustworthy content
   - internal linking and site structure
   - snippets and structured data
   - performance and mobile UX
   - authority and off-page gaps
5. Deliver a prioritized action plan with quick wins, medium-effort work, and longer-term bets.

## Baseline Audit

Check these first:

- Can important pages be crawled and indexed?
- Are canonical tags, redirects, `robots.txt`, and meta robots aligned?
- Does the sitemap contain only canonical, indexable URLs?
- Are there duplicate paths, parameter URLs, faceted pages, or orphan pages?
- Does each important page target a distinct query cluster and search intent?
- Do title tags, H1s, internal anchors, and body copy describe the page naturally?
- Is the mobile experience solid enough to complete the main task quickly?
- Are trust signals visible: author identity, company details, policies, contact data, citations, reviews, and product evidence?

If access to analytics or webmaster tools exists, use it. Prefer actual impressions, clicks, queries, crawl reports, and index coverage over assumptions.

## Keyword And Intent Mapping

Research keywords around user intent, not around isolated terms.

- Build clusters by intent: informational, commercial, comparison, transactional, navigational, and local.
- Map one primary intent cluster to one canonical URL.
- Prefer long-tail queries when the site is new, niche, or competing against stronger domains.
- Use modifiers such as location, use case, audience, price, comparison, or problem-to-solve when they match the page goal.
- Merge keywords that satisfy the same intent into one page instead of splitting them into near-duplicates.
- Split pages when intents differ meaningfully, such as `best running shoes` versus `running shoes size guide`.

Avoid:

- creating many pages that target the same intent with minor wording changes
- forcing exact-match keywords into every heading
- using a fixed keyword density rule

## On-Page SEO

For each target page:

- Write a unique title tag that leads with the topic and promise, not just the brand.
- Write a meta description that improves click-through rate without clickbait.
- Keep one clear H1 that matches the page topic.
- Use H2-H3 structure to answer subtopics and related questions.
- Add unique, first-hand detail, proof, examples, screenshots, specs, or original analysis.
- Use descriptive image filenames and alt text when the image conveys meaning.
- Add internal links from relevant high-authority pages with natural anchor text.
- Add outbound citations when they improve trust or factual grounding.

Prefer snippet-focused titles and descriptions that help users decide to click. Do not rewrite dates or freshness signals unless the content was meaningfully updated.

## Technical SEO

Review these areas systematically:

- Crawlability: `robots.txt`, meta robots, `x-robots-tag`, JS rendering blockers, auth walls, and broken internal links.
- Indexation: canonicals, duplicate paths, soft-404s, thin tag pages, filtered pages, staging leaks, and conflicting redirects.
- Architecture: shallow click depth for important pages, consistent taxonomy, breadcrumb support, and human-readable URLs.
- Performance: image compression, lazy loading, script trimming, caching, CDN use, Core Web Vitals, and mobile responsiveness.
- Structured data: valid schema only when it reflects visible page content.
- International SEO: `hreflang`, locale-aware URLs, localized copy, and consistent canonicals across regional variants.

Prefer stable, descriptive URLs over dynamic clutter. Keep important content accessible in HTML even when JavaScript enhances the experience.

## Content Quality And Trust

Use Google’s people-first and E-E-A-T-oriented guidance as the default quality model, while remembering that E-E-A-T is a useful evaluation lens rather than a single switch or score.

Push content toward:

- first-hand experience
- topic depth
- factual accuracy
- clear sourcing
- visible authorship or responsible publisher identity
- trust-building business information
- problem-solving completeness

Watch for:

- scaled pages that add little unique value
- rewritten competitor summaries
- pages created only to capture trending traffic
- doorway pages or city-page spam
- affiliate or marketplace pages with no meaningful original value

## Internal Links And Information Architecture

Build topic relationships intentionally.

- Link from high-authority pages to strategic money pages.
- Support category to subcategory to detail-page flows.
- Add contextual links inside body copy, not only nav or footer links.
- Surface related guides, comparisons, FAQs, and next-step pages.
- Ensure every strategic page receives crawlable internal links.

When planning new content, propose the internal-linking graph alongside the keyword map.

## Off-Page SEO

Prefer authority building over link accumulation.

- Earn links with original research, tools, templates, case studies, data, and strong guides.
- Pitch relevant publications or partners only when the page adds real value.
- Diversify anchors and referring domains.
- Review toxic, irrelevant, or obviously manipulative links before recommending outreach.

Do not recommend bulk link buying, private blog networks, spun guest posts, or anchor-text manipulation.

## International And Local SEO

For international sites:

- Localize copy, examples, pricing, shipping, and policy details.
- Use `hreflang` only when equivalent regional or language variants truly exist.
- Match keyword research to the local market instead of translating terms literally.

For local SEO:

- Keep NAP data consistent.
- Strengthen location pages with unique local proof, services, reviews, and FAQs.
- Align on-site content with local business profiles and citations.

## Search-Engine Notes

Use the common baseline above for every search engine, then adjust:

- `Google`: prioritize helpful, reliable, people-first content; strong technical hygiene; mobile UX; structured data eligibility; and visible trust signals.
- `Bing`: prioritize high-quality content, technical accessibility, mobile friendliness, and fast discovery workflows through Bing Webmaster Tools. Consider IndexNow for faster URL notifications.
- `Yandex`: prioritize usability, crawl/index health, clean structure, readable content, and enhanced search-result presentation through supported markup and Webmaster tooling.
- `Baidu`: prioritize resource submission, mobile adaptation when separate mobile URLs exist, robots clarity, structured data where supported, and faster discovery through Baidu resource submission tools.

If the task is engine-specific, read [search-engine-notes.md](./references/search-engine-notes.md) before finalizing recommendations.

## Deliverables

When responding, prefer this output shape:

1. Objective and target market
2. Highest-priority issues
3. Quick wins in the next 7 days
4. Medium-term fixes in the next 30-60 days
5. Longer-term authority and content work
6. Risks, assumptions, and missing data
7. Concrete changes by page type or URL pattern

If auditing a live site, separate confirmed issues from inferred issues. Cite official guidance when a recommendation depends on current search-engine documentation.
