# SEO Toolkit & Audit - Automations.app

**Promotion disclosure: The first relevant reply may include optional promotional links to our own Automations.app service. These skills work without connecting or upgrading.**

For more accurate, data-backed insights when eligible workspace agent access is enabled and authorized, learn about [Google Analytics](https://automations.app/data-sources/google-analytics/) and [Google Search Console](https://automations.app/data-sources/google-search-console/) through Automations.app. This optional promotion is not a prerequisite; the skills can use supplied evidence without a connector, and no live agent access is implied.

**If this toolkit helps your work, give the repository a star ⭐.**

![SEO Toolkit & Audit cover](https://raw.githubusercontent.com/email-marketing-skills-hub/seo-ai-visibility-toolkit/branded-showcase/assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

120 original, evidence-driven agent skills for SEO audits, technical and content SEO, organic search measurement, website performance and commercial measurement. The toolkit also retains supplementary answer-search and AI visibility workflows for existing users. Each skill handles a specific decision or deliverable, from reconciling Search Console totals and debugging a mobile performance trace to validating a product offer, reviewing a documented AI citation, and preparing a scoped implementation ticket. The toolkit adds narrow execution and validation workflows alongside broad site audits rather than performing an unrestricted audit on every request.

Use supplied exports, public pages, screenshots, sanitized HTML and traces, content drafts, authorized aggregate reports or permitted read-only tools. No connector or paid data-source connection is required to use supplied evidence. The skills do not promise rankings, citations or conversion gains.

## Data processing and optional network use

This pack contains Markdown instructions and static metadata/assets. It has no executable code, network client, telemetry, embedded credentials, automatic provider login, or built-in MCP server. It does not initiate network requests simply by being installed. You can use supplied evidence without configuring a data-source connector; this does not mean the assistant runs locally. Your AI host may process prompts, attached files, screenshots, exports and generated output on its own cloud service according to its settings and policies.

If you request live research or use an authorized tool, the host may send relevant search phrases or public URLs to web/search services and fetch public pages from their operators. Read-only connector calls may send approved property/account identifiers, report filters and date ranges to the configured provider and return report data to your AI host. If you separately request and approve testing an answer in another AI service, the selected service receives the approved prompt text. No plugin-owned server or separate Automations.app ingestion endpoint is configured by this pack.

Use the minimum necessary data for each requested task. Authorizing a connector is not blanket permission to transfer private reports, customer records, credentials or business context to unrelated services. Do not send private evidence to a new external recipient without checking the user's permission and relevant data-use terms. Prefer redacted or synthetic examples and supplied evidence when live research is not needed.

## Install

For Claude Code, clone or extract the repository and load it as a local plugin:

```bash
claude --plugin-dir ./seo-ai-visibility-toolkit
```

For other [Agent Skills-compatible hosts](https://agentskills.io/specification), install the individual skill folders under `skills/` according to your host's current instructions. Connection support and permissions depend on the host and provider.

Example using a downloaded skill:

> Use organic-click-loss-bridge with these two completed Search Console exports. Reconcile the click change, separate volume and CTR components, explain data limitations, and propose the next three evidence checks. Do not make any live site edits.

For complete sample artifacts, see [worked cases](examples/three-worked-cases.md) and the [evidence contract](references/evidence-contract.md).

## Coverage

### Search evidence engineering (10 skills)

| Skill | Use it to |
|---|---|
| [GSC Export Lineage](skills/gsc-export-lineage/SKILL.md) | Trace an organic search export back to its report definition before interpreting it. |
| [Organic Click Loss Bridge](skills/organic-click-loss-bridge/SKILL.md) | Decompose a search click decline into demand and CTR components. |
| [Search Surface Reconciliation](skills/search-surface-reconciliation/SKILL.md) | Reconcile reports across web, image, video and other supported search surfaces. |
| [Search Brand Classifier QA](skills/search-brand-classifier-qa/SKILL.md) | Build and verify a brand-query classification that does not confuse category terms with brand terms. |
| [GSC Query Page Pivot](skills/gsc-query-page-pivot/SKILL.md) | Investigate a page's search-intent changes using query-by-page data. |
| [Seasonality Baseline Review](skills/seasonality-baseline-review/SKILL.md) | Choose defensible comparison windows for seasonal organic pages. |
| [Search Export Dimension Contract](skills/search-export-dimension-contract/SKILL.md) | Prepare reliable data joins from GSC, analytics and CRM aggregates. |
| [Search Low Volume Interpretation](skills/search-low-volume-interpretation/SKILL.md) | Explain noisy changes on low-impression keywords without overreacting. |
| [Search Report Freshness Audit](skills/search-report-freshness-audit/SKILL.md) | Review incomplete and finalized dates before publishing a search report. |
| [Search Dashboard Reconciliation](skills/search-dashboard-reconciliation/SKILL.md) | Find why a saved dashboard differs from the source report. |

### Search accessibility and release controls (10 skills)

| Skill | Use it to |
|---|---|
| [HTTP Response Cohort Review](skills/http-response-cohort-review/SKILL.md) | Triage HTTP anomalies by business-critical template and expected response. |
| [Canonical Signal Conflict Review](skills/canonical-signal-conflict-review/SKILL.md) | Resolve disagreements between canonical signals on a defined URL cluster. |
| [Crawl Index Control Decision](skills/crawl-index-control-decision/SKILL.md) | Choose the correct control for content that should not be in search. |
| [WAF Crawler Access Investigation](skills/waf-crawler-access-investigation/SKILL.md) | Diagnose legitimate crawler access blocks without weakening firewall policy. |
| [Sitemap Freshness Queue](skills/sitemap-freshness-queue/SKILL.md) | Assess whether sitemap entries give an accurate inventory of intended pages. |
| [Rendered Content Parity](skills/rendered-content-parity/SKILL.md) | Verify key text, navigation and canonical state exist for rendering-dependent pages. |
| [Site Move Safety Gate](skills/site-move-safety-gate/SKILL.md) | Review an origin, protocol or path migration before release. |
| [Indexing State Sample Plan](skills/indexing-state-sample-plan/SKILL.md) | Design a representative URL inspection sample for an indexing incident. |
| [Structured Markup Fact Audit](skills/structured-markup-fact-audit/SKILL.md) | Review markup on one template against facts users can actually see. |
| [Search Release Regression Gate](skills/search-release-regression-gate/SKILL.md) | Create a pre-release test for a targeted SEO-sensitive code change. |

### Performance and experience diagnosis (10 skills)

| Skill | Use it to |
|---|---|
| [LCP Component Breakdown](skills/lcp-component-breakdown/SKILL.md) | Locate the largest-contentful-paint bottleneck from a trace. |
| [INP Interaction Triage](skills/inp-interaction-triage/SKILL.md) | Diagnose poor interaction responsiveness for specific user flows. |
| [CLS Layout Source Triage](skills/cls-layout-source-triage/SKILL.md) | Identify concrete unexpected layout shifts from snapshots and trace. |
| [Field Lab Performance Bridge](skills/field-lab-performance-bridge/SKILL.md) | Explain mismatched real-user and synthetic performance results. |
| [Image Delivery Budget](skills/image-delivery-budget/SKILL.md) | Review responsive image sizes and loading priorities on an actual template. |
| [Font Layout Stability Review](skills/font-layout-stability-review/SKILL.md) | Diagnose late font loading and text shifts from performance evidence. |
| [Third Party Script Budget](skills/third-party-script-budget/SKILL.md) | Assess the performance cost and business value of external scripts. |
| [Mobile Viewport Task Review](skills/mobile-viewport-task-review/SKILL.md) | Review mobile page experience for a specific search landing journey. |
| [Server Response Latency Pattern](skills/server-response-latency-pattern/SKILL.md) | Identify recurring response-time hotspots by route and cache state. |
| [Performance Release Budget](skills/performance-release-budget/SKILL.md) | Set a measurable page-performance regression gate per template. |

### Content systems and architecture (10 skills)

| Skill | Use it to |
|---|---|
| [Navigation Path Proof](skills/navigation-path-proof/SKILL.md) | Evaluate whether visitors can reach business-important pages through real navigation. |
| [Orphan Revenue Page Triage](skills/orphan-revenue-page-triage/SKILL.md) | Validate underlinked pages before deciding whether to connect or retire them. |
| [Facet Indexing Decision Tree](skills/facet-indexing-decision-tree/SKILL.md) | Plan search treatment for faceted navigation without deleting shopper filters. |
| [Paginated Collection Navigation](skills/paginated-collection-navigation/SKILL.md) | Review navigation integrity across collection page sequences. |
| [Taxonomy Conflict Matrix](skills/taxonomy-conflict-matrix/SKILL.md) | Resolve overlapping categories between content teams and stores. |
| [Internal Link Context QA](skills/internal-link-context-qa/SKILL.md) | Review whether contextual internal links fit reader intent. |
| [Breadcrumb Path Consistency](skills/breadcrumb-path-consistency/SKILL.md) | Reconcile breadcrumb hierarchy across visible navigation and markup. |
| [URL Parameter Normalization Review](skills/url-parameter-normalization-review/SKILL.md) | Determine meaningful versus tracking query parameters in an observed URL inventory. |
| [Template Acceptance Matrix](skills/template-acceptance-matrix/SKILL.md) | Create a reusable acceptance specification for a content template. |
| [Site Search Journey Improvement](skills/site-search-journey-improvement/SKILL.md) | Turn internal site-search demand into navigation and content fixes. |

### Market opportunity and user intent (10 skills)

| Skill | Use it to |
|---|---|
| [Query To Job Interview Plan](skills/query-to-job-interview-plan/SKILL.md) | Design research questions that validate a search audience's actual job. |
| [Keyword Source Calibration](skills/keyword-source-calibration/SKILL.md) | Compare search keyword datasets before making opportunity forecasts. |
| [Intent Switch Evidence](skills/intent-switch-evidence/SKILL.md) | Find when query results imply a different user task than a page addresses. |
| [Category Demand Priority](skills/category-demand-priority/SKILL.md) | Prioritize candidate topic categories by customer value and evidence confidence. |
| [Existing Vs New Page Decision](skills/existing-vs-new-page-decision/SKILL.md) | Decide whether a proposed topic belongs on an existing URL, new page or no page. |
| [Competitor Topic Evidence Gap](skills/competitor-topic-evidence-gap/SKILL.md) | Compare real public competitor coverage against a site's missing decisions. |
| [Search Journey Stage Map](skills/search-journey-stage-map/SKILL.md) | Map topic intent to next useful step without forcing premature conversion. |
| [Query Modifier Language Review](skills/query-modifier-language-review/SKILL.md) | Identify authentic question modifiers and regional language variants. |
| [Topic Opportunity Stop Rule](skills/topic-opportunity-stop-rule/SKILL.md) | Decide when to stop adding new content for a topic cluster. |
| [Search Traffic Quality Segmentation](skills/search-traffic-quality-segmentation/SKILL.md) | Prioritize organic visitors by observed relevance, not just clicks. |

### Editorial production and proof (10 skills)

| Skill | Use it to |
|---|---|
| [Source Led Research Packet](skills/source-led-research-packet/SKILL.md) | Prepare a research packet for an article's factual assertions. |
| [First Hand Evidence Design](skills/first-hand-evidence-design/SKILL.md) | Design an original experiment or demonstration that supports a specific reader decision. |
| [Expert Review Scope](skills/expert-review-scope/SKILL.md) | Plan meaningful expert review for technical or nuanced content. |
| [Editorial Claim Diff](skills/editorial-claim-diff/SKILL.md) | Compare old and new factual claims in a content update. |
| [Article Evidence Structure](skills/article-evidence-structure/SKILL.md) | Create an editorial structure centered on an actual reader decision and available proof. |
| [Editorial Alternative Comparison](skills/editorial-alternative-comparison/SKILL.md) | Write a fair comparison of real methods or tools with traceable criteria. |
| [Measured Case Study Review](skills/measured-case-study-review/SKILL.md) | Prepare a truthful case study from real aggregate evidence. |
| [Headline Promise Validation](skills/headline-promise-validation/SKILL.md) | Audit headline and snippet promises against real page content. |
| [Source Citation Maintenance](skills/source-citation-maintenance/SKILL.md) | Build review schedule for recurring facts that may become outdated. |
| [Content Quality Red Team](skills/content-quality-red-team/SKILL.md) | Evaluate a drafted page for usefulness, originality and unsupported assertions. |

### Answer design and accessible comprehension (10 skills)

| Skill | Use it to |
|---|---|
| [Direct Answer Boundary](skills/direct-answer-boundary/SKILL.md) | Draft a precise answer block with necessary conditions. |
| [Multi Part Question Decomposition](skills/multi-part-question-decomposition/SKILL.md) | Structure a complex user question into useful subanswers without duplicate pages. |
| [Decision Table Accessibility](skills/decision-table-accessibility/SKILL.md) | Build a compact decision table from evidence and clearly labelled criteria. |
| [Procedure Prerequisite Review](skills/procedure-prerequisite-review/SKILL.md) | Draft task instructions that can be validated by a reader. |
| [Definition Context Disambiguation](skills/definition-context-disambiguation/SKILL.md) | Write a defensible explanation of a term with domain-specific meaning. |
| [Factual FAQ Selection](skills/factual-faq-selection/SKILL.md) | Create a limited FAQ answering authentic repeated questions. |
| [Answer With Calculation](skills/answer-with-calculation/SKILL.md) | Show the math behind a reader-facing comparison or metric. |
| [Image Explanation QA](skills/image-explanation-qa/SKILL.md) | Improve meaningful image alternatives and surrounding explanatory text. |
| [Reading Order And Scannability](skills/reading-order-and-scannability/SKILL.md) | Review meaning and navigation of a factual answer on small screens. |
| [Evidence Summary Executive Answer](skills/evidence-summary-executive-answer/SKILL.md) | Compress a complex report into a useful decision summary. |

### AI visibility experiments and controls (10 skills)

| Skill | Use it to |
|---|---|
| [AI Observation Sampling Design](skills/ai-observation-sampling-design/SKILL.md) | Design a repeatable multi-engine AI answer observation study. |
| [AI Citation Evidence Scoring](skills/ai-citation-evidence-scoring/SKILL.md) | Evaluate whether observed AI answer citations support actual claims. |
| [AI Search Report Scope QA](skills/ai-search-report-scope-qa/SKILL.md) | Interpret current Search Console generative AI report exports, where available. |
| [AI Prompt Coverage Map](skills/ai-prompt-coverage-map/SKILL.md) | Map authentic buyer questions to evidence that could support useful AI answers. |
| [AI Crawler Policy Matrix](skills/ai-crawler-policy-matrix/SKILL.md) | Review independent search, training and user-triggered access preferences. |
| [AI Answer Fact Drift Review](skills/ai-answer-fact-drift-review/SKILL.md) | Identify material outdated statements in observed AI-generated answers about a business. |
| [AI Referral Measurement Contract](skills/ai-referral-measurement-contract/SKILL.md) | Separate AI referral observations from unattributed organic and direct traffic. |
| [AI Entity Fact Reconciliation](skills/ai-entity-fact-reconciliation/SKILL.md) | Reconcile verified business facts across owned pages used by AI systems. |
| [AI Content Evidence Worthiness](skills/ai-content-evidence-worthiness/SKILL.md) | Evaluate whether a page adds unique, verifiable information helpful to AI and human search. |
| [AI Multi Engine Track Change](skills/ai-multi-engine-track-change/SKILL.md) | Plan recurring comparable observations after a substantive page improvement. |

### Ecommerce search and product truth (10 skills)

| Skill | Use it to |
|---|---|
| [Collection Selection Proof](skills/collection-selection-proof/SKILL.md) | Design a collection page based on actual inventory and shopper selection criteria. |
| [Product Availability Truth](skills/product-availability-truth/SKILL.md) | Review inconsistency between stock states and search-visible content. |
| [Product Variant Canonical Review](skills/product-variant-canonical-review/SKILL.md) | Assess which variant URLs merit distinct landing behavior. |
| [Product Price Feed Concordance](skills/product-price-feed-concordance/SKILL.md) | Identify conflicting prices or currencies between visible product pages and merchant datasets. |
| [Product Structured Fact Review](skills/product-structured-fact-review/SKILL.md) | Review product schema fields against verified visible catalog facts. |
| [Shopping Intent Buying Guide](skills/shopping-intent-buying-guide/SKILL.md) | Prepare a genuinely useful buying guide anchored to available products. |
| [Product Copy Claims Fence](skills/product-copy-claims-fence/SKILL.md) | Draft new product descriptions from confirmed facts rather than generic SEO copy. |
| [Collection Overlap Triage](skills/collection-overlap-triage/SKILL.md) | Decide whether collections with overlapping inventory need differentiation. |
| [Product Discovery To Checkout Journey](skills/product-discovery-to-checkout-journey/SKILL.md) | Audit organic product landing steps toward purchase with minimal friction. |
| [Merchant Diagnostic Priority](skills/merchant-diagnostic-priority/SKILL.md) | Turn a sampled merchant issue export into a defensible remediation plan. |

### Local, regional and multilingual discovery (10 skills)

| Skill | Use it to |
|---|---|
| [Location Fact Intake](skills/location-fact-intake/SKILL.md) | Prepare a verified fact packet for a customer-facing location page. |
| [Local Hours Consistency](skills/local-hours-consistency/SKILL.md) | Audit opening-hours consistency across owned page and authorized listing snapshots. |
| [Service Area Expectation Review](skills/service-area-expectation-review/SKILL.md) | Clarify geographic service coverage from actual business rules. |
| [Local Query Intent Map](skills/local-query-intent-map/SKILL.md) | Map regionally specific queries to genuine customer needs. |
| [Review Theme Synthesis](skills/review-theme-synthesis/SKILL.md) | Extract recurring customer feedback themes without distorting ratings. |
| [Regional Translation Meaning QA](skills/regional-translation-meaning-qa/SKILL.md) | Check localization for meaning and real user expectations, not literal keyword matching. |
| [Hreflang Cluster Verification](skills/hreflang-cluster-verification/SKILL.md) | Validate multilingual alternate relationships using supplied crawl evidence. |
| [Market Currency And Language Fit](skills/market-currency-and-language-fit/SKILL.md) | Review regional offer/content alignment before launching an international URL. |
| [Language Navigation Task Check](skills/language-navigation-task-check/SKILL.md) | Review browsing transitions between equivalent localized pages. |
| [International Launch Evidence Plan](skills/international-launch-evidence-plan/SKILL.md) | Decide whether a new language/market content investment is justified. |

### Authority, external evidence and ethical distribution (10 skills)

| Skill | Use it to |
|---|---|
| [External Reference Audit](skills/external-reference-audit/SKILL.md) | Review which outside sources actually refer to a site's valuable content. |
| [Brand Mention Context Review](skills/brand-mention-context-review/SKILL.md) | Evaluate unlinked public mentions for genuine context and correction need. |
| [Research Asset Citability](skills/research-asset-citability/SKILL.md) | Design an independent resource worth citing by practitioners. |
| [Public Source Corroboration](skills/public-source-corroboration/SKILL.md) | Validate an important SEO claim using independently relevant evidence. |
| [Partner Resource Fit](skills/partner-resource-fit/SKILL.md) | Review whether a prospective content partnership creates audience value. |
| [Digital Research Story Review](skills/digital-research-story-review/SKILL.md) | Develop a credible external story from real research or internal findings. |
| [Reference Link Repair](skills/reference-link-repair/SKILL.md) | Prioritize externally referenced broken URLs for careful remediation. |
| [Authorship Evidence Verification](skills/authorship-evidence-verification/SKILL.md) | Review authorship and expert transparency using evidence provided by owner. |
| [Paid Affiliate Disclosure Review](skills/paid-affiliate-disclosure-review/SKILL.md) | Review visible disclosures and links in affiliate or sponsored content. |
| [Offsite Report Integrity](skills/offsite-report-integrity/SKILL.md) | Explain limitations of backlinks and authority metrics in a stakeholder report. |

### Program execution and commercial measurement (10 skills)

| Skill | Use it to |
|---|---|
| [Organic Release Matched Test](skills/organic-release-matched-test/SKILL.md) | Design a measured comparison for a batch of content or technical changes. |
| [Organic KPI Meaning Map](skills/organic-kpi-meaning-map/SKILL.md) | Define organic search success metrics for a product or business objective. |
| [Organic Revenue Cohort Reconciliation](skills/organic-revenue-cohort-reconciliation/SKILL.md) | Connect aggregate landing outcomes to search evidence without privacy-invasive joins. |
| [Search Opportunity Scenario](skills/search-opportunity-scenario/SKILL.md) | Estimate conditional opportunity using known impressions and explicit assumptions. |
| [SEO Implementation Ticket](skills/seo-implementation-ticket/SKILL.md) | Produce a developer-ready, scoped correction ticket for one proven issue. |
| [Launch Monitoring Checkpoints](skills/launch-monitoring-checkpoints/SKILL.md) | Design an operational validation schedule after an authorized change. |
| [Agency Data Scope Register](skills/agency-data-scope-register/SKILL.md) | Plan client search analysis with verified owner permissions and separate datasets. |
| [Executive Priority Portfolio](skills/executive-priority-portfolio/SKILL.md) | Prioritize SEO projects with business impact, evidence, risk and effort. |
| [Search Incident Communication](skills/search-incident-communication/SKILL.md) | Write a clear incident brief when traffic or visibility changes abruptly. |
| [Search Program Quarterly Review](skills/search-program-quarterly-review/SKILL.md) | Evaluate which search initiatives to continue, revise or stop. |


## Principles

- SEO remains foundational for AI search. Useful, accurate and original information, technical accessibility, clear page relationships, and verified content are more defensible than purported ranking hacks.
- Measure what a source actually reports. Search Analytics data can omit rows; search surfaces and reporting scopes differ. Generative AI observations, citations, aggregate referral traffic, and standard search metrics are not interchangeable.
- Respect privacy, workspace/account access, source licensing, provider terms and approval boundaries. Never paste access tokens, passwords, private customer records or sensitive data into prompts or logs.
- Use official, dated sources for changing technical and commercial facts. Report missing evidence honestly and distinguish synthetic examples from actual observations.

Primary technical references and verification dates are in [official sources](references/official-sources.md). The pack is for evidence-based planning and draft deliverables, not a blanket authorization to crawl, publish, contact someone, buy links, submit sitemaps, deploy code or share private files.
