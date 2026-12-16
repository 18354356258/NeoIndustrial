# Academic materials — AAAI-27 Bridge (Bench2Evidence)

Public academic materials for: **Deployment Evidence from a Live Industrial Platform: Tool Gating, Execution Governance, and What We Refused to Automate**
Chenglong Zhang, Luchang Cui — Shandong Innovation Precision Technology Co., Ltd.

Accepted for a poster at the AAAI-27 Bridge Programme *From Agent Benchmarks to Deployment Evidence* (Bench2Evidence),
Montréal, 16–17 February 2027 (non-archival).

| File | What it is |
| --- | --- |
| `NeoIndustrial_AAAI27_BridgeB2_paper_8pages.pdf` | The paper, 8 pages (AAAI-27 format, camera-ready revision) |
| `NeoIndustrial_AAAI27_BridgeB2_poster_A0.pdf` | The poster, A0 portrait, one page |
| `NeoIndustrial_AAAI27_BridgeB2_talk_15min_EN.mp4` | The 15-minute talk: English narration, English and Chinese subtitles |

## Acceptance

- **Venue:** AAAI-27 Bridge Programme, *From Agent Benchmarks to Deployment Evidence* (Bench2Evidence),
  Montréal, 16–17 February 2027. Non-archival.
- **Decision:** Accept — presented as a **poster** (submission #79). Notification: 14 December 2026.
- **Review:** one official review, rating 6 (marginally above acceptance threshold), confidence 4;
  recommendation: poster. This camera-ready revision answers the two points the review asked for — the
  definition of the recall metric and the failure-class claim — and adds the run provenance of the six constraints.
- **Also accepted:** statement of interest (#13) for the Bridge audit teams.

## The paper (8 pages)

Three kinds of deployment evidence from a platform that runs on one aluminium-extrusion line
(six machines, 262 tags, 30 drivers, 253 tools):

- **Exposure** — three gates in front of the tool surface, and the measurement that followed:
  search recall@15 on twenty shop-floor questions went from 7/20 to 20/20; schemas per turn from 62 to 22;
  schema payload per turn from 6,588 to 2,374 tokens.
- **Authority** — the action is a ticket, not a call: dry run on the dispatch path, named approval (two at level two),
  time-to-live, interlocks and breakers, all-or-nothing batches, no promised rollback, and reconciliation with five
  verdicts including *undeterminable*.
- **Failure** — four failure classes, and what a task-success metric does with each one.

The read path is in daily use. The write path is implemented and has never executed an action on a production
machine tool. The paper closes with five questions for benchmark designers.

## The poster (A0, single page)

Same three evidence blocks, the two tables from the paper (measurements; failure classes), the five questions,
and a QR code to this repository.

## The talk (15 minutes, English)

Narrated in English with burned-in English and Chinese subtitles; prepared so that the paper can be presented
by a colleague. It opens with a short greeting in Chinese (with English subtitles), shows the running platform
and its semantic graph, and ends on the five questions.

## Notes

- The governance layer described in the paper is closed source; the test rigs, the raw data and the specification are released.
- No benchmark was run and no baseline model was compared: the numbers are a single-site deployment observation.
- Contact: Chenglong Zhang <751326339@qq.com>
