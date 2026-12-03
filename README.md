# Verifying one claim about your model

> 🇷🇺 [Русская версия](README.ru.md)

Evgeniy Dolgov. 15 years in backend and architecture. One person, not an agency. "We" below means the author; for paid work an external reviewer is engaged.

**YOU PROVIDE:** One claim. Code and settings. Data, or a run on your side.

**WHAT WE DO:** We fix criteria before the run. We reproduce the computation. We run null-data checks.

**YOU GET:** Confirmed / not confirmed / not enough data. Where the conclusion does not apply.

## Confirmed on public artifacts (November 2026)

- [FINAL-Bench weather archive](https://huggingface.co/datasets/FINAL-Bench/Weather-Model-Forecast-Archive/discussions/1): four elements in one config broke the loader; README lead_days mismatch. Maintainer fixed both in commit d45a5d0f. Fix independently verified.
- [DemandCast Zenodo 2.0.0](https://github.com/open-energy-transition/demandcast/issues/458): release built before the population correction of PR #443. Confirmed in writing by the maintainer; republication declined.
- AnalyzeIt coverage check: a sample-size question led the maintainer to find error scaling by series level under fixed-size noise. Code changed, before/after published. Owner-reported numbers. (LinkedIn thread with the company page; permalink not retrievable, LinkedIn account restricted since 27.11.2026.)

Primary artifacts: https://huggingface.co/datasets/FINAL-Bench/Weather-Model-Forecast-Archive/discussions/1 (FINAL-Bench), https://github.com/open-energy-transition/demandcast/issues/458 (DemandCast); AnalyzeIt: LinkedIn thread, permalink unavailable (account restricted).

These are structural findings on public artifacts, found by reading and mechanical checks. They are not runs of the eight-audit battery. No commercial engagement.

## A typical failure

The model showed 3% error in tests and 12% in production. The tests fed it the actual
weather for the same day. In production only the forecast is available in advance.
The model was looking into the future, and the test did not catch it.

## Why you can trust this

In our open example, a naive check took pure noise for signal in 36 of 50 cases.
We measured it and published it, along with the cases where our method does not work.
That number shows the failure mode of naive checks, not our procedure.
How many errors our own procedure misses is published in the open verifier
track record: github.com/sensus-stoa/energy-verdict-track-record. The current
record version and its numbers live there; this page does not duplicate them.

## Price and timeline

Reference: 800-1200 EUR, exact price after a scope assessment, 3-5 business days
from receiving the materials.

## What we do not do

We do not train the model. We do not issue a certificate. We do not promise it will never break.

## Contacts

- Example: [github.com/sensus-stoa/permutation-test-ml](https://github.com/sensus-stoa/permutation-test-ml) - synthetic data; not yet tested on real power-sector data
- What the example is: a complete worked case of the same method - claims (C-01..C-05), an evidence bundle, the verdict V-PTM-001, and the limitations list. The schemas in schemas/ were derived from it.
- Verification protocol: [https://github.com/sensus-stoa/permutation-test-ml/tree/main/trust](https://github.com/sensus-stoa/permutation-test-ml/tree/main/trust)
- Detailed description: [https://github.com/sensus-stoa/engineering-verdict/blob/main/service-description.md](https://github.com/sensus-stoa/engineering-verdict/blob/main/service-description.md)
- Contact: beattle1984@gmail.com · LinkedIn [https://www.linkedin.com/in/evgeny-dolgov-research/](https://www.linkedin.com/in/evgeny-dolgov-research/) - account restricted since 27.11.2026; email is the reliable path.

---

Build the PDF: `typst compile one-pager.typ one-pager.pdf` (Typst 0.15+).
Russian surface: `one-pager-ru.typ` builds `one-pager-ru.pdf` (its text lives in README.ru.md).
The one-pager text is agreed; text and number edits are the owner's call.
