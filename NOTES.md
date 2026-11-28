## Changed from the plan

No functional deviations. Implemented the app in one buildless `index.html`, with inline styles, data, and JavaScript. The 25-row fictional ledger contains 15 sales/refund records, four expense records, and six aggregated staffing records. Recurring balances and staffing people/FTE fields supplement the requested fields so churn, growth, margin, and headcount can be calculated directly from the same dataset. All five topics have five distinct numeric results and topic-specific assumption labels. Revenue runs synchronously on load; unmatched queries retain the previous result and list supported topics.

The invented Northstar Cloud data includes three currencies, quarter-boundary transactions, deferred amounts, a refund, cancellations, downgrades, expansions, contractors, part-time staff, and future hires. Fixed exchange rates, reporting windows, staffing aggregation, and cost treatment are disclosed on the page. No imagery or external assets were needed.

## Could not do

None. A Node VM with a minimal DOM harness loaded and executed the actual inline script and verified the initial five answers, 25 ledger rows, form submission, all five sample chips, 25 unique assumption labels, five distinct values per topic, unmatched-query feedback, and retained answers. Static checks verified meaningful initial HTML, local asset references, and absence of network APIs. No build step or dependencies are required; open `index.html` directly.

## Omitted for lack of a service

None. Everything specified works locally. Real language understanding, persistence, and custom data uploads remain out of scope as requested; no external service is needed.
