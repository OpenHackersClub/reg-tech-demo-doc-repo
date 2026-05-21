# PRD — reg-tech-demo-doc-repo

> Status: **seed / scaffold**. Companion documentation + data repository for the [reg-tech-demo](https://github.com/OpenHackersClub/reg-tech-demo) product. The product PRD lives in that sibling repo; this file scopes only what *this* repo contains and why.

## What this repo IS

A read-mostly corpus + dataset repo that feeds the reg-tech-demo product. It bundles three artefact classes used by the demo:

1. **Regulator policy snapshots** — plain-text excerpts of HKMA and MAS circulars/notices under `policies/HKMA/` and `policies/MAS/`. Source material for RAG / obligation-extraction over HK + SG AML/CFT, CDD, sanctions, and virtual-asset rules.
2. **AML transaction dataset** — the Kaggle [`haroldg/time-series-of-transactions-money-laundering`](https://www.kaggle.com/datasets/haroldg/time-series-of-transactions-money-laundering) corpus mirrored under `data/time-series-of-transactions-money-laundering/` (companies, transactions, event order, fraud labels — train/test splits). Source material for transaction-graph / classification demos.
3. **Document samples** — scanned reg-doc artefacts (e.g. the Swiss home-purchase agreement PDF at the repo root) used for OCR / document-understanding demos.

## What this repo is NOT

- Not the product. Application code, agents, RAG pipelines, and UI live in [reg-tech-demo](https://github.com/OpenHackersClub/reg-tech-demo).
- Not a canonical regulatory source. All `policies/**` files are point-in-time snapshots — see the per-regulator `STALENESS_NOTE.md` for currency caveats. For HKMA, BRDR (`https://brdr.hkma.gov.hk/`) is canonical; for MAS, the regulator's own site is canonical.
- Not authoritative for the dataset. The Kaggle dataset is mirrored for reproducibility; the upstream dataset card is authoritative on schema, licence, and provenance.

## Layout

```
policies/
  HKMA/   # text snapshots of HKMA circulars
  MAS/    # text snapshots of MAS notices/circulars + STALENESS_NOTE.md
data/
  time-series-of-transactions-money-laundering/  # Kaggle mirror
templates/  # (reserved — currently empty)
vault/      # specs + agent inbox (PRD, pulse reports, etc.)
Swiss_Home_Purchase_Agreement_Scanned_Noise_forparticipants.pdf
README.md   # dataset bootstrap instructions
```

## Out-of-scope

- Refreshing policy snapshots to current regulator text. Requires human review against the source register (BRDR for HKMA, MAS website for SG). See `policies/MAS/STALENESS_NOTE.md` for the known-stale window.
- Adding new jurisdictions. Restricted to HK + SG for the demo.
- Productising RAG / retrieval indices. Indices live with the consumer in the sibling repo.

## Update rhythm

- **Policy snapshots**: refresh on a regulatory-change trigger (e.g. MAS revised AML/CFT notices effective 2025-07-01), tracked via per-regulator staleness notes. Not on a fixed cadence.
- **Dataset mirror**: refresh only if the upstream Kaggle dataset changes — pinned for demo reproducibility.
- **PRD**: edit when scope of the repo changes (new artefact class, new jurisdiction, new consumer).

## See also

- Sibling product repo: [reg-tech-demo](https://github.com/OpenHackersClub/reg-tech-demo) — product PRD, agent design, RAG/graph pipelines.
- Agent inbox: `vault/inbox/` — pulse reports (opportunity, PRs, drift, audit) drop here.
