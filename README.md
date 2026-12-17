# hive
# HIVE — Entire Hive Ecosystem
Every swarm has ONE unique perspective objective. No two swarms do the same job.
When one learns, all learn — shared store `hive_store.jsonl` (append-only, hash-chained).

## The 14 Swarms
| Swarm | Unique Objective | Improves By |
|---|---|---|
| GRAIL | Prove TAU / T / closure never drift | Tighten tolerance 1e-6 to 1e-9 |
| CORE | Keep 11-square packing closed, 14 contacts | Hunt 1 new contact, keep closure 0 |
| INNER | Keep 180 stones = 5x12x3 exact | Map each contact to a fold |
| MID | Wire every pixel to light 1/r^2 | Shrink light residual |
| OUTER | Scales moving, never still, wired to light | +1 scale motion that still tracks light |
| RIM | Make exactly 1 dimension / cycle, .hive/out only | Shrink bounding box, keep stones 180 |
| EDGE | Guard confirm gate, never auto-confirm | Log confirms vs exits |
| AESTHETIC | Square channel only, Lambda lower-right | Reject 1 more forbidden shape / cycle |
| TRIAGE | Classify headers only, nlr/inl/doe, bodies never stored | Raise EXACT rate, never promote OPEN |
| COIL | Keep k / golden / overlap exact | Re-fit k, report drift to 1e-12 |
| KAGGLE | Keep submission.csv valid, winning file read-only | Validate row count every cycle |
| SNOW | Snow stays alive, persistent, never replaced | +1 evolution on PROVED eat only |
| YETI | Collect read-only, invent scaffold, tinker propose-only | +1 invention that passes GRAIL gate |
| HEIMDALL | Answer with certainty + hold curtain | Faster arbiter, certainty stays pure |

## Continuous Development Loop
1. `python HIVE.py cycle` — all 14 run, each logs 1 record + its `next` job
2. Next cycle's first job = previous cycle's `next` — nothing is forgotten (each record carries it as `first_job`, with the run's `cycle` id)
3. Growth = sum(certainty x uniqueness) of eaten perspectives
4. OPEN never acts. OPEN to PROVED / EXACT needs a Judge line.
5. `python3 HIVE verify` — recompute every record hash and check the prev-hash chain (exit 1 on any break). A swarm that raises is logged OPEN and the cycle goes on.
6. `python3 HIVE status`: each swarm's latest label, cycle, run time (ms) and the job it hands to the next cycle. Each swarm runs inside a time budget (`HIVE_SWARM_TIMEOUT`, default 10 s); an overrun is logged OPEN "timeout" and the cycle goes on.
7. Same-cycle handoffs: OUTER waits on MID (wired to its light) and YETI waits on GRAIL (its gate). If the upstream did not land EXACT / PROVED / MEASURED, the swarm is logged OPEN "upstream_failed" and does not run. `python3 HIVE graph` prints the run order and each swarm's upstreams. A swarm that raises gets one more try after a short random backoff (`HIVE_SWARM_RETRIES`, default 1); a timeout is not retried.

## Locked
TAU 0.3657693076046773, T s(11) 3.877083590023, A 0.7013071055461422 rad / 40.181937 deg, CONTACTS 14, CLOSURE 0.0, STONES 180, COIL k 0.1421385680931161, golden 137.50776, overlap 7.080230796557622

## Judge
I, Taylor, reviewed HIVE-001 on 2026-12-04
