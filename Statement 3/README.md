# MAS technical assignment — Dormant assets policy intelligence

An evidence-grounded agentic RAG demonstration comparing the supplied Swiss Bankers Association (2015) factsheet and HM Treasury (2014) review. This is historical policy analysis, not current legal advice.

## Reproduce
Python 3.11 recommended. From the extracted repository directory:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook MAS_Agentic_Policy_Analysis.ipynb
```
Run all cells. Alternatively: `jupyter nbconvert --to notebook --execute --inplace MAS_Agentic_Policy_Analysis.ipynb`.

The bundled executed notebook is an offline human-authored reference run, not a completed LLM experiment. No API key is needed for this mode. Outputs include a comparison CSV, evidence ledger, evaluation diagnostics and management charts.

## Live free-tier experiment
Create an API key at https://openrouter.ai/keys. Set the account spending limit to zero if available. In the same terminal, before starting Jupyter:

```bash
export OPENROUTER_API_KEY='your-key' # never commit this
export RUN_LIVE=1
export OPENROUTER_MODEL='openrouter/free'
jupyter notebook MAS_Agentic_Policy_Analysis.ipynb
```
For repeatability choose a specific available `:free` model from https://openrouter.ai/models; the notebook checks advertised zero prompt/completion pricing. The free router may change models between requests. No paid fallback is implemented. Live execution overwrites outputs; preserve the baseline before running. Failed cases abstain; inspect agent_log.json for actual responses and model identifiers. The 40-call cap may prevent completing some cases when repairs are needed. Live inference has not been tested with credentials. ChatGPT Free and OpenRouter are separate services.

## Repository layout
- `MAS_Agentic_Policy_Analysis.ipynb`: executed notebook with explanations and code.
- `data/`: supplied PDFs (verify permission before public redistribution; use a private repository if unsure).
- `outputs/`: reference comparison, evidence, diagnostics, charts and empty live-call log.
- `requirements.txt`: dependencies.

## Evaluation caveats
Retrieval and citation diagnostics are not semantic accuracy or hallucination rates. Independent legal review and held-out test questions are needed for deployment. The reference answers are hand-authored, not synthetic LLM responses. Physical PDF page IDs identify citations. See notebook for source scope, threat controls and paid API roadmap.
