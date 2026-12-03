date: 2026-12-03T14:41:32Z
resolved: 185 (was 184)

380 log lines | 380 unique questions
fetching 380 posts...
first pass: 33 fetch failures — cooling down 30s and retrying those...

RESOLVED binary: 185 | Brier 0.1757 (lower=better, 0.25=coinflip) | LogLoss 0.5344

Reliability (predicted bucket vs actual yes-rate):
   0- 10% | n= 24 | actual 17%
  10- 20% | n= 52 | actual 12%
  20- 30% | n= 28 | actual 25%
  30- 40% | n= 15 | actual 40%
  40- 50% | n= 16 | actual 38%
  50- 60% | n= 13 | actual 69%
  60- 70% | n= 11 | actual 45%
  70- 80% | n= 15 | actual 67%
  80- 90% | n=  7 | actual 71%
  90-100% | n=  4 | actual 100%

RESOLVED multiple-choice: 30 | avg ln p(winner) -1.421 | multiclass Brier 0.7214

RESOLVED numeric/discrete/date: 136 | P10-P90 coverage 81% (target ~80%) | P2.5-P97.5 coverage 92% (target ~95%) | beyond-declared-tails: 6

OFFICIAL scores captured on 351 question(s): SPOT PEER total = 175.97 (prize share ∝ max(0, total)²)

Wrote data/resolved.jsonl (351 resolved) — the ground-truth that gates every change.

SUPERVISOR SHADOW A/B (46 resolved fired-questions):
  geo-odds (submitted)        Brier: 0.2266
  ship-policy (high-conf only) Brier: 0.2782  ← geo-odds better/tied
  diagnostic (always-trust)    Brier: 0.2614
  high-confidence overrides (7): geo-odds 0.3018 vs supervisor 0.6411
  Gate: flip use_supervisor=True only if ship-policy wins on ≥30 fired resolutions.

BLF SHADOW A/B (59 resolved):
  submitted (ensemble geo-odds) Brier: 0.2150
  belief-loop (shadow)          Brier: 0.2283  ← ensemble better/tied
  Gate: promote the BLF to the forecaster seat only if it wins on ≥40 resolutions.
