# Lab 05: TripWise Planning Panel (Module 5)

Build a travel assistant that remembers a traveller's changing needs, asks a Budget Steward and an Experience Curator the same question, and uses a third agent to combine their advice without hiding the trade-offs. Code, not the model, checks the final plan against the budget, time and walking limits. Session 2 adds memory comparisons, a ReAct-style repair loop, Reflexion-style retries, debate and Mixture-of-Agents panels, failure diagnosis and a framework survey.

## Files
| File | What it is |
|---|---|
| `Module_5_TripWise_Planning_Panel.ipynb` | The lab notebook. The activity catalogue, conversation and expected outputs are inside it. |

## Before you start
1. If this is your first session, do the one-time setup in the repo's `README.md`. You can skip the notebook's install commands: the repo's `.venv` and `.env` already cover them.
2. Run cell 1 of `START_HERE.ipynb` to make sure you have the latest version.
3. Open this notebook, check the kernel (top right) says **.venv**, and run the cells in order.

The notebook starts in offline mode (`USE_API = False`) with fixed example agent outputs, so you can do the first pass without the API. For live runs, set `USE_API = True`, then restart the kernel and run all cells. Session 2 is capped at 80 live calls per run. Model: `gpt-4.1-mini`. Do not paste your API key into the notebook.
