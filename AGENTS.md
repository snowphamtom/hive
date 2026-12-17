<!-- Guidance for AI coding agents. Patterns adopted (written fresh, not copied):
     - authority/boundaries + progressive disclosure: agentskills/agentskills (Apache-2.0) AGENTS.md, commit 83021e2be457a9b6679148719c1f6074f0ad975e
     - nested AGENTS.md, closest file wins: code-yeongyu/pi-nested-agents-md (MIT), commit 2b2652f0123b36450150e9a653f4f23ed9223228
     See CREDITS.md. -->
# AGENTS.md — hive

One stdlib Python script, `HIVE`, runs 14 swarms. Each swarm has one objective. Every run appends hash-chained records to `hive_store.jsonl` in the current directory.

## Authority
- `HIVE` (the script) is authoritative. `README.md` and `SWARMS` describe it. If they disagree, the script wins.
- The file is named `HIVE`, not `HIVE.py`. The README and `hive` notes mention `HIVE.py` and `CREATE_AND_PUSH.sh`, but neither file is in this repo.
- If a subfolder ever gets its own `AGENTS.md`, read it as well (closest file wins).

## Commands (Python 3.12+)
All of these were run on 2026-12-15 CT from a scratch copy, and every one exited 0.

| Purpose | Command | Exit |
|---|---|---|
| List swarms | `python3 HIVE list` | 0 |
| Run one cycle (appends to `./hive_store.jsonl`) | `python3 HIVE cycle` | 0 |
| Verify every record hash and the prev-hash chain | `python3 HIVE verify` | 0 |
| Latest label, cycle, ms and handoff per swarm | `python3 HIVE status` | 0 |
| Run order and same-cycle upstreams (DEPENDS) | `python3 HIVE graph` | 0 |
| Syntax check | `python3 -m py_compile HIVE` | 0 |

`python3 HIVE verify` exits 1 if any record or link is broken. Each swarm has a time budget (`HIVE_SWARM_TIMEOUT`, default 10 s); a swarm that overruns is logged OPEN "timeout" and the cycle goes on.
A swarm whose upstream in `DEPENDS` did not land EXACT/PROVED/MEASURED is logged OPEN "upstream_failed" without running; a cycle in `DEPENDS` is refused. A swarm that raises is retried `HIVE_SWARM_RETRIES` times (default 1) with full-jitter backoff; timeouts are not retried. `graph` checked 2026-12-16 CT, exit 0.

## Before you commit
1. In a scratch copy, run `python3 HIVE cycle && python3 HIVE verify`. Both should exit 0.
2. Don't commit `hive_store.jsonl` or `__pycache__/` from a test run.
3. Don't change the locked constants at the top of `HIVE` unless a Judge line approves it (README, "Judge" section).

## Rules
- Never open, read, or commit `.env` files or any file named `SECRETS.md`. No secrets in code or records.
- TRIAGE reads headers only. Never store message bodies.
- OPEN never acts. Moving OPEN to PROVED or EXACT needs a Judge line. Keep labels and claims measured.
