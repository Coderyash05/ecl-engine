# ECL Engine — RBI 2026 Expected Credit Loss Directions

From 1 April 2027, Indian banks must set aside money for loan losses **before** they happen, not
after. The rules are the RBI's *Asset Classification, Provisioning and Income Recognition
Directions, 2026* (issued 27 April 2026). This repository is a Python engine that applies those
rules end to end to a real mortgage portfolio, and shows what they do to the final number.

> **Data notice.**
> - **Freddie Mac data is not included or redistributed in this repository.** Download the
>   Single-Family Loan-Level Dataset yourself from Freddie Mac, under Freddie Mac's terms of use.
>   Only aggregate results (no loan-level rows) are tracked.
> - Models are estimated on US data, so the results are **not Indian risk estimates**.
> - **The India results are synthetic** (a book derived from US loans with Indian product
>   features); they are **not real risk estimates** for any Indian lender.
> - Validation is developer self-validation, not independent validation.

## In one minute

- **What it does.** For every loan, it asks three questions: how likely is the borrower to stop
  paying, how much would be lost if they did, and how much is still owed? It combines the answers
  across three economic scenarios (bad, normal, good) to get the expected loss, then applies
  the RBI's rules on top.
- **What it runs on.** 1.375 million real US home loans from Freddie Mac (1999–2026). On
  31 March 2026, about 349,000 of them were still active, worth USD 82.3bn. An adapter runs the
  same engine on a synthetic Indian home-loan book.
- **The main finding.** The model expects USD 155m of losses. The RBI rules raise the provision
  to USD 1,230m, about eight times as much. Most of the increase comes from **loans that were
  restructured**: the rules keep them in the highest-risk bucket, with minimum provisions that
  rise toward 100% over time, even though most of them aren't 90+ days overdue.
- **Why that matters.** How a bank maps its loan modifications onto the RBI's stressed-assets
  rules can move its provision more than any risk model. Under other reasonable readings of the
  rules, the same book's provision ranges from about **USD 420m to USD 1.6bn**.

![Model ECL vs provision by stage](docs/img/ecl_provision_by_stage.png)

## How it works

**1. Sort every loan into one of three stages.**

| Stage | Meaning | Rule that puts a loan here | Provision covers |
|---|---|---|---|
| 1 | Healthy | No significant rise in risk since the loan was made | Next 12 months of expected loss |
| 2 | Warning signs | More than 30 days overdue, or lifetime default risk at least 2.5× its level at origination (and up 0.5 points) | Expected loss over the loan's whole remaining life |
| 3 | Bad | More than 90 days overdue, or restructured because the borrower was in difficulty | Expected loss over the loan's whole remaining life |

The engine records which rule moved each loan, so every stage decision can be traced.

**2. Estimate expected loss for each loan.**

Expected loss = **PD** × **LGD** × **EAD**, discounted to today's money:

- **PD (probability of default):** how likely the borrower is to stop paying. A scorecard
  predicts the next 12 months, and a second model extends it over the loan's life, allowing for
  borrowers who repay early.
- **LGD (loss given default):** the share of the balance lost after selling the house, allowing
  for borrowers who catch up on their own.
- **EAD (exposure at default):** how much is still owed at the time of default. For a mortgage,
  this shrinks as the borrower repays.

**3. Weight three economic scenarios.** Downside, central and upside paths for house prices,
GDP and interest rates, weighted 20% / 60% / 20%. The RBI requires a probability-weighted
average, not a single forecast.

**4. Apply the RBI minimums.** The RBI sets minimum provisions by product and stage. For housing
loans: 0.25% in Stage 1, 1.5% in Stage 2, and in Stage 3 from 10% in the first year up to 100%
after four years. The bank books whichever is higher, the model or the minimum.

**5. Report and compare.** The engine produces the disclosure tables the RBI requires (Annex 4)
and compares the result with what the old provisioning rules would have required.

## Results

| | US book, 31 Mar 2026 | US book, 31 Mar 2023 | Synthetic India, 31 Mar 2026 |
|---|---|---|---|
| Loans in Stage 1 / 2 / 3 | 333,110 / 8,138 / 7,693 | 269,381 / 4,798 / 6,128 | 332,832 |
| Amount lent out | USD 82.3bn | USD 57.3bn | Rs 101,296 crore |
| Expected loss from the model | USD 154.7m | USD 75.8m | - |
| **Provision after RBI minimums (as % of loans)** | **USD 1,229.9m (1.49%)** | **USD 767.2m (1.34%)** | **Rs 468.8 crore (0.46%)** |
| Provision under the old rules | USD 1,281.7m | USD 851.1m | Rs 395.4 crore |
| Extra provision needed on switching | 0 (new rules need less) | 0 | Rs 73.4 crore |
| Bad loans (gross NPA) | - | - | 0.79% (set to match RBI's 0.8%) |

**Where the USD 1,230m comes from (31 March 2026):**

| | Model | RBI minimums add | Provision |
|---|---|---|---|
| Stage 1 | USD 40m | USD 192m | USD 232m |
| Stage 2 | USD 38m | USD 4m | USD 42m |
| Stage 3 | USD 76m | USD 879m | USD 955m |

Of the 7,693 Stage 3 loans, 5,243 are there because they were restructured, not because they
are 90+ days overdue.

## How good is the model?

- **Ranking borrowers by risk:** Gini 0.80 on held-out loans and 0.69–0.75 on later years the
  model never saw. (Gini runs from 0, no better than random, to 1, perfect.)
- **Predicting defaults:** tested from March 2023, actual defaults over the next 12 months were
  1.11× the predicted count. Stage 1 was spot on (1.00×); Stage 2 was under-predicted (1.30×).
- **Predicting losses:** actual losses were far below the prediction (0.09×), because most
  defaulted borrowers caught up and the loss model is cautious for recent years.
- **Early warning:** only 33% of defaults were in Stage 2 beforehand; most went straight from
  healthy to default.

## What's still open

- **The restructuring treatment needs review.** It rests on my reading of the RBI's
  stressed-assets rules and drives 65% of the provision. Other readings move the provision by
  −66% to +29%. Logged as finding H-1.
- **No independent validation.** I built, own and validated the models myself.
- **The minimums hide model weaknesses.** For example, the lifetime model under-predicts
  defaults for 2007 loans (10.2% vs. 14.1% actual), but this doesn't show in the provision
  while the minimums apply.
- **US data, Indian rules.** The results show how the rules behave on a real mortgage book with
  a full credit cycle, not what an Indian bank would provision.

Full list: [limitations, overlays and findings](docs/limitations.md).

## Technical overview

For readers who want the detail: the 12-month PD is a WoE logistic scorecard; point-in-time PD
uses a Vasicek cycle index driven by house prices and GDP; lifetime PD is a competing-risk hazard
model (default vs. prepayment); scenarios are anchored to SPF / FOMC SEP forecasts with a VAR;
LGD is P(no cure) × discounted severity on indexed LTV. 259 unit tests check each RBI rule with a
hand-built example, and every RBI value sits in one config file with its paragraph reference.

```mermaid
flowchart LR
    A[Freddie Mac files<br/>FHFA / FRED / SPF / SEP] --> B[Loan-month panel<br/>default flags]
    B --> C[12-month TTC PD<br/>WoE scorecard]
    B --> D[LGD: P no cure x severity<br/>EAD, secured portion]
    C --> E[PIT PD: Vasicek Z<br/>macro satellite]
    E --> F[Lifetime PD<br/>competing-risk hazard]
    G[Macro scenarios<br/>20 / 60 / 20, reversion] --> E
    G --> D
    F --> H[Staging<br/>SICR, backstop, RSA restructuring]
    D --> I
    H --> I[ECL per scenario<br/>weighted, discounted]
    I --> J[Overlays CO-3 / CO-5<br/>prudential floors]
    J --> K[Provision<br/>Annex 4 tables]
    K --> L[Transition vs old rules<br/>CET1 add-back]
    M[Governance: overrides<br/>inventory, validation] -.-> H
    M -.-> K
```

## Quickstart

```bash
git clone <this repository> && cd ecl-engine
python -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
pytest && ruff check .
```

Get the data yourself (it is not redistributed here):

- Freddie Mac sample files (`sample_orig_YYYY.txt`, `sample_perf_YYYY.txt`, Release 47) into `data/raw/`.
- US macro data into `data/macro/`: FHFA All-Transactions HPI by state (`hpi_at_state.csv`) and
  for the US (`USSTHPI.csv`); FRED series `A191RL1Q225SBEA` (real GDP growth), `MORTGAGE30US`,
  `UNRATE`, `FEDFUNDS`, `GS10`; the Philadelphia Fed SPF median forecasts (`medianGrowth.xlsx`,
  `medianLevel.xlsx`); the FOMC Summary of Economic Projections PDFs named in `config/scenarios.yaml`.
- For the India adapter, the RBI DBIE / MoSPI series listed in `config/india.yaml` into
  `data/macro/india/` (see [docs/india_adapter.md](docs/india_adapter.md)).

Then run the pipeline in order:

```bash
ecl build-panel                 # Module 1: loan-month panel and QC (~10 min)
ecl build-pd-dataset            # Module 2a
ecl train pd-12m                # Module 2b
ecl train pd-pit --rebuild-cells
ecl train pd-lifetime           # Module 3
ecl scenarios && ecl crisis-replay && ecl scenario-pd     # Module 4
ecl train lgd                   # Module 5
ecl run                         # Modules 6-8: staging, ECL, floors for every reporting date
ecl report                      # Module 10: Annex 4 tables and transition
ecl validate --date 2023-03-31  # Module 11: backtest and M-1 check
ecl india                       # Module 12: SYNTHETIC Indian book
ecl governance inventory        # Module 9: model inventory check
```

Fit commands (`ecl train`, `ecl scenarios`, `ecl crisis-replay`) run with one BLAS thread and
deterministic LightGBM, so identical inputs give bit-identical outputs. A full run takes about
2.5 hours on a laptop.

Every output records the git commit and clean-tree flag of the code that produced it. The
repository history was consolidated into a single commit at release, so commit hashes quoted in
the outputs, the model inventory and the model CHANGELOGs refer to the pre-release development
history.

## Documentation

- [Reviewer summary](docs/summary.md) — two pages.
- [Methodology](docs/methodology/) — one document per component: [data](docs/methodology/data.md),
  [12-month PD](docs/methodology/pd_12m.md), [PIT PD](docs/methodology/pd_point_in_time.md),
  [lifetime PD](docs/methodology/pd_lifetime.md), [scenarios](docs/methodology/scenarios.md),
  [LGD and EAD](docs/methodology/lgd_ead.md), [staging](docs/methodology/staging.md),
  [ECL and floors](docs/methodology/measurement_floors.md),
  [reporting and transition](docs/methodology/reporting_transition.md),
  [governance](docs/methodology/governance.md).
- [Regulatory mapping](docs/regulatory_mapping.md) — RBI paragraph → code → test.
- [Validation report](docs/validation_report.md) and the
  [limitations, overlays and findings register](docs/limitations.md).
- [India adapter](docs/india_adapter.md) (SYNTHETIC) · [Glossary](docs/glossary.md).
- RBI texts used: [docs/reference/](docs/reference/). Model CHANGELOGs and cards: `models/*/`.

## Licence

The code is released under the [MIT License](LICENSE). The licence covers this repository's code
and documentation only. It does not cover the Freddie Mac Single-Family Loan-Level Dataset, which
is not included here and is used under Freddie Mac's own terms, or the RBI texts in
`docs/reference/`.
