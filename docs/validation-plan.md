# Kiosk Vision — Validation Plan

## Acceptance journeys
| ID | Journey | Pass condition |
|---|---|---|
| KV-01 | Resolve known demo product | Correct target resolved, or confirmation requested when ambiguous |
| KV-02 | Confirm business | Correct identity and data status visible |
| KV-03 | Browse catalogue | Only available entries returned |
| KV-04 | Open product | Correct image/specifications and provenance |
| KV-05 | Ask about GPU/CPU | Relevant explanation; no invented configuration facts |
| KV-06 | Ask upgradeability | Exact-model evidence or explicit uncertainty |
| KV-07 | Ask about display | OLED/IPS, size, resolution, refresh rate are not guessed |
| KV-08 | Compare devices | Comparable fields aligned; missing values explicit |
| KV-09 | Recommendation | Based on stated workload; trade-offs explained |
| KV-10 | Ask price/stock/warranty | Unavailable data clearly identified |
| KV-11 | Business handoff | Pending request not described as payment or confirmed fulfilment |
| KV-12 | Network/API failure | Clear retry/error state; no fabricated fallback |
| KV-13 | Camera permission denied | Web simulation remains usable |
| KV-14 | Interrupt/mute speech | User can stop speech and control audio |

## Evidence
Record environment, data state, expected/actual result, short recordings, provenance, Lens Studio Preview behavior, web behavior, errors, and p50/p95 latency once measurable.

## Initial performance targets
Engineering targets, not measured results:
- cached business context: under 500 ms;
- product lookup: under 1 second;
- comparison: under 1.5 seconds;
- contextual response: under 2 seconds where network permits.

Measure on representative devices and networks. Report actual p50/p95 and identify cold-start/provider delays.

## Hackathon evidence
The SPECS submission requires a public YouTube demo under two minutes showing Lens Studio Preview and the Lens in use. The recording must distinguish demo catalogue data from real stock.
