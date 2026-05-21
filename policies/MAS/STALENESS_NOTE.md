# MAS policy snapshot — staleness notice

> **The MAS policy files in this directory are a point-in-time snapshot and predate the revised AML/CFT notices and guidelines that took effect on 2025-07-01.** Treat them as historical reference, not current regulatory text.

## What changed on 2025-07-01

MAS issued revised AML/CFT notices and guidelines for financial institutions and Variable Capital Companies (VCCs) that came into force on **2025-07-01**. Headline shifts likely to make this snapshot wrong in subtle, demo-breaking ways:

- **Proliferation financing (PF) folded into ML risk.** PF is now an explicit risk pillar inside the ML/TF/PF framework, not a parallel regime. Risk assessments, EDD triggers, and STR taxonomy expand accordingly.
- **STR (Suspicious Transaction Report) timelines tightened.** Filing windows and internal-escalation expectations are stricter than the prior text.
- **Trust / legal-arrangement diligence raised.** Beneficial-ownership and source-of-wealth expectations for trusts, foundations, and similar arrangements are more prescriptive.
- **Sanctions-screening expectations sharpened**, including for non-face-to-face onboarding flows.

Anything in this directory that touches PF, STR mechanics, trust diligence, source-of-wealth, or sanctions screening should be assumed **out of date** until refreshed against the post-2025-07-01 notices.

## Authoritative sources

When consuming these files (RAG, gap detection, etc.), prefer the canonical MAS publications over this snapshot:

- MAS official notices and guidelines: <https://www.mas.gov.sg/regulation/notices>
- Plain-English summary of the 2025-07-01 revisions (third-party): <https://www.allenandgledhill.com/sg/perspectives/articles/30883/sgkh-mas-publishes-revised-amlcft-notices-and-guidelines-for-financial-institutions-and-variable-capital-companies>

## Refreshing this snapshot

Out of scope for an automated agent. Requires a human (compliance-literate) pass to:

1. Diff each file in this directory against the current MAS notice it was extracted from.
2. Add new notices issued since the snapshot date (notably the revised AML/CFT notices, anything PF-specific, and any post-2025-07 circulars).
3. Update file headers with the source URL and the MAS issue/revision date.

Until then, anything in this directory that hits AML/CFT, CDD, STR, sanctions, or PF should be **caveated in downstream demos** rather than presented as current law.
