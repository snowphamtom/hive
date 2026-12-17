# Credits

Outside sources that shaped this repo, with license and commit. Ideas only; all code here is written fresh.

- Carry-forward handoff (each swarm's last `next` becomes its `first_job`): idea after https://github.com/langchain-ai/langgraph-swarm-py (MIT), commit 794fdb2d970ad4ade931b853498182163553d900.
- One cycle id on every record of a run: idea after https://github.com/openai/openai-agents-python (MIT), commit 27255a638b5075005cc2ce20d6256202713b693a (one trace id groups a run's spans).
- Prev-hash chain + `verify` command: same pattern as snowphamtom/swarm's ledger.
- `AGENTS.md` (authority/boundaries section, pointing to sources instead of repeating them, closest-`AGENTS.md`-wins note): ideas after https://github.com/agentskills/agentskills (Apache-2.0) `AGENTS.md`, commit 83021e2be457a9b6679148719c1f6074f0ad975e, and https://github.com/code-yeongyu/pi-nested-agents-md (MIT), commit 2b2652f0123b36450150e9a653f4f23ed9223228. Written fresh.
- Per-swarm time budget (worker joined with a timeout; overrun logged OPEN, cycle continues): idea after https://github.com/crewAIInc/crewAI (MIT) `Agent.max_execution_time` / `_execute_with_timeout` in lib/crewai/src/crewai/agent/core.py, commit 17a3510d6b7d180f4148200ae7d33549e695006f. Written fresh with stdlib `threading`; per-swarm `ms` durations extend the cycle-id trace idea above.
- Same-cycle handoff graph (`DEPENDS`; a swarm runs only if every upstream landed, else OPEN `upstream_failed`): idea after https://github.com/apache/airflow (Apache-2.0) TriggerRule ALL_SUCCESS / upstream_failed, airflow-core/src/airflow/task/trigger_rule.py, commit 2819ca7fa110b26f77f83ebd32954eeacc35a511. Written fresh; cycle check uses stdlib `graphlib`.
- Retry with full-jitter exponential backoff for a swarm that raises: idea after https://github.com/jd/tenacity (Apache-2.0) `wait_random_exponential` in tenacity/wait.py, commit 72a0d432ffbd14ef7f5d8d41798a3c296db53cfd. Written fresh.
