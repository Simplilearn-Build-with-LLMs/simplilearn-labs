# Lab 04: The Service Quality Judge

Grade the same customer-support responses as a human reviewer and with an LLM judge, using one shared policy and rubric. Then measure where you and the judge agree, look closely at the cases where you disagree, and test whether response style alone changes the judge's score.

## Files
| File | What it is |
|---|---|
| `Module_4_Service_Quality_Judge.ipynb` | The lab notebook. The policy, rubric and test cases are inside it. |

## Before you start
1. If this is your first session, do the one-time setup in the repo's `README.md`.
2. Run cell 1 of `START_HERE.ipynb` to make sure you have the latest version.
3. Open this notebook, check the kernel (top right) says **.venv**, and run the cells in order.

The notebook starts in offline mode (`USE_API = False`) with fixed example judge outputs, so you can do the first pass without the API. For live runs, set `USE_API = True`, then restart the kernel and run all cells. Model: `gpt-4.1-mini`. Do not paste your API key into the notebook.
