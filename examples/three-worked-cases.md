# Three worked cases

All are synthetic practice scenarios, not real customer results.

## Reconcile the change before diagnosing it

Let I0 and I1 be impressions for the baseline and comparison windows, and C0 and C1 clicks. If both impression totals are positive, r0=C0/I0 and r1=C1/I1. Define the volume component as (I1-I0)*r0 and the rate component as I1*(r1-r0). This ordered decomposition exactly sums to C1-C0; reversing the order changes how the interaction term is allocated. State the chosen convention. If impressions are zero, do not divide: mark the rate unavailable, report the count change and handle that cohort separately.

Example: three groups produce the following observed counts.

| Cohort | Before impressions/clicks | After impressions/clicks | Estimated volume effect | Estimated rate effect |
|---|---:|---:|---:|---:|
| Product A | 10,000 / 400 | 8,000 / 240 | -80 | -80 |
| Product B | 5,000 / 100 | 6,000 / 180 | +20 | +60 |
| Other observed | 2,000 / 80 | 2,000 / 60 | 0 | -20 |

Before is 580 clicks; after is 480; observed change -100, and the effects sum to -100. Compare those sums with the separately exported property totals. If actual property totals are 700 and 590, the dataset covers 82.9% and 81.4% of observed clicks in each window. The total change is -110, so report -100 explained by supplied cohorts and -10 residual. Do not call the residual "other keywords" unless the source guarantees disjoint cohorts. A CTR decline might reflect query mix, device changes, search appearance or a page issue. It is not evidence that title tags caused the decline. Choose an inspection sample from Product A and check inventory availability, page response, query mix and dated deployment records.

If the user wants a to-do: prioritize the largest absolute contribution with verifiable evidence, not the largest relative percentage. For a small group, label uncertainty rather than force a precise diagnosis. Retain the raw counts and formula cells so another analyst can reproduce the result.

## Make the observation repeatable

Define an objective before selecting queries: e.g., "Does our independently researched export guide appear as an attributable source in answers to common reporting questions?" Create groups across real reader tasks: definition, troubleshooting, comparison and task completion. Select a manageable fixed set of prompts with a documented sampling reason, not a cherry-picked set already known to produce the brand. Record engine and product/version label if observable, location/language, account state, whether search was available, date/time, visible query, response identity and citations. Do not access restricted services or circumvent quotas; use user-supplied screenshots, licensed reports or explicitly approved tools.

A simple design: 12 prompts (3 per task group), two repetitions under the same specified conditions, yields 24 observed answers for one engine if all complete. Assign outcomes: exact cited source, another owned source, brand mention without citation, no observed mention, unavailable/failed. Keep categories disjoint for the primary outcome; factual support is a separate measure. If five answers cite the exact guide, report 5/24=20.8% of completed observations, not "20.8% market visibility." If two tests failed, report 5/22 completed, 2 unavailable, and keep the 24 planned denominator explicit. Count per response rather than individual repeated links if the question is response incidence. For a follow-up, freeze the sample before substantive page changes; repeat after sufficient time appropriate to the provider and report differences with conditions. Do not attribute the difference solely to the page update. Retrieval systems change and answers vary.

A useful audit table includes prompt ID, group, engine, attempt, scope, exact citation URL, claim supported, unsupported statement, evidence date and notes. Redact private prompt content and account identity where not needed. If an engine lacks visible citations, mark citation field unavailable rather than inventing URL or saying the page was never retrieved. Keep search engine metrics, AI citations and observed analytics referrals distinct. No placement guarantee or unauthorized automated recurring checks.

## Verify the exact offer and market

Join by merchant product ID and variant/SKU rather than by a fuzzy product title. Record feed retrieval time, storefront capture time, country, language, currency, selected variant, price type (regular/sale), applicable taxes, shipping context and URL. Before judging a mismatch, verify the selected offer is the one the feed row describes and the price is effective at both observation times. Distinguish localization/region redirects from data mapping errors.

Example fixture:
| Offer | Feed | Landing | Context | Verdict |
|---|---|---|---|---|
| SKU-A-blue-US | USD 40 | USD 40 | US blue selected | matches |
| SKU-A-blue-UK | GBP 35 | USD 40 | US default selected | inconclusive; verify correct UK variant/URL |
| SKU-B | USD 60 sale | USD 70 | same variant/market/time | mismatch; inspect sale window and authoritative data |
| SKU-C | EUR 25 | page requires sign-in | intended public audience | blocked/unknown; verify public product requirement |

For case C do not sign in to collect data unless authorized; a publicly inaccessible product page can make the evidence incomplete. For B check source product record and approved promotion dates. Draft the smallest mapping correction, identify whether feed or page drives the discrepancy, and propose an owner verification using a fresh sample after the next legitimate processing interval. If price depends on buyer status or conditional discounts, record the visible terms, not a fabricated universal value. If a mismatch may affect billing or taxes, route to the appropriate owner rather than give legal or monetary certainty.

Present source/timestamp evidence for each issue, affected SKU count, expected value and confirmation check. Do not edit feed or storefront prices, trigger reprocessing, or claim merchant approval. A passed structured data check doesn't establish offer accuracy or guaranteed display; merchant feedback should be read separately.

For further procedures, choose the corresponding skill and supply current evidence.
