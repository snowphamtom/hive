# Credits

Outside sources that shaped this repo, with license and commit. Ideas only; all code here is written fresh.

- Carry-forward handoff (each swarm's last `next` becomes its `first_job`): idea after https://github.com/langchain-ai/langgraph-swarm-py (MIT), commit 794fdb2d970ad4ade931b853498182163553d900.
- One cycle id on every record of a run: idea after https://github.com/openai/openai-agents-python (MIT), commit 27255a638b5075005cc2ce20d6256202713b693a (one trace id groups a run's spans).
- Prev-hash chain + `verify` command: same pattern as snowphamtom/swarm's ledger.
