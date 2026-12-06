# SEO, AEO & GEO Audit Playbook

The process and checklist I use to audit a website for classic search (SEO) and for AI search: answer engines (AEO) and generative engines like Google AI Overviews and ChatGPT (GEO).

I've used this approach in-house (98thPercentile; five Akshaya Patra / Hare Krishna Movement websites) and on a freelance Shopify store audit (Aug 2026). Client data is not included here.

## 1. Scope and baseline
- Agree the goal (leads, bookings, donations, sales) and the 5–10 page types that matter.
- Baseline from Google Search Console, GA4 and a Semrush estimate. *Third-party traffic figures are estimates and are labelled that way.*

## 2. Technical SEO
- Crawl with Screaming Frog: status codes, redirects, canonicals, noindex, orphan pages.
- robots.txt and XML sitemap match the canonical URL list.
- Core Web Vitals (PageSpeed Insights / CrUX).
- Mobile rendering and internal-link depth.

## 3. On-page and content
- One clear search intent per page; title, meta description and H1 match it.
- Keyword gap vs competitors, grouped into topic clusters (e.g. ~10,000 keywords → ~50 clusters for a multi-site roadmap).
- Thin or duplicate content; missing FAQs; internal links from hubs.

## 4. Conversion checks
- Every key page has a working CTA, form or booking path (audits often find broken booking buttons or missing enquiry forms).

## 5. Local SEO
- Google Business Profile completeness, categories, NAP consistency, review responses.

## 6. AI search readiness (AEO / GEO)
- **Answer-first copy:** the direct answer in the first 1–2 sentences under each question heading.
- **Structured data** that matches visible content: FAQPage, Article, Organization, LocalBusiness/Product where relevant.
- **Entity consistency:** same name, address and descriptions across site, GBP and major profiles.
- **Crawler access:** review robots rules for AI crawlers (e.g. GPTBot, Google-Extended) as a business decision; optional `llms.txt` guide to key pages.
- **Citations check:** ask the main questions in AI tools and note which sources get cited.

## 7. Output
A ranked fix list: issue → evidence → fix → owner → effort → how to verify. Top 5 first.

> No ranking or AI-citation outcome is guaranteed; the playbook is about removing blockers and making content easy to understand and cite.
