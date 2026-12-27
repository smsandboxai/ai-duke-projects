# Assessment Project

Notebook-based prototypes for AI-assisted product discovery and planning.

## Project contents

- Task 1 `product_discovery_agent.ipynb` explores product discovery with LangChain.
- Task 2 `product_planning_workflow.ipynb` explores product planning with LangChain and LangGraph.
- Task 3 `Task_3.ipynb` runs Product Analysis, Solution Design, and Product Manager agents concurrently. The Product Manager waits for both specialist results, then creates a final product strategy.
- Task 4 `compare_frameworks.ipnb` compares the three previous approach to the Agentic AI implementation
- `designing_the_workflow.md` describes the workflow design.
- `wf_output_files/` contains the JSON planning inputs used by `Task_3.ipynb`.

The Task 3 workflow writes separate JSON results for each agent and an Excel table of the final product strategy to `product_strategy_output/`.

## Requirements

Use Python 3.13 and install the project dependencies:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

In VS Code, select the `.venv` interpreter as the notebook kernel.

## Azure configuration

Copy `.env.example` to `.env` and fill in the Azure settings:

- `AZURE_API_KEY`
- `AZURE_BASE_URL`
- `AZURE_DEPLOYMENT_NAME`
- `AZURE_API_VERSION`

Use your Azure OpenAI deployment name for `AZURE_DEPLOYMENT_NAME`. `AZURE_BASE_URL` can be the Azure resource endpoint or its `/openai/v1` endpoint. `AZURE_API_VERSION` is used with the resource endpoint form; `/openai/v1` does not require it. Keep `.env` private; it is excluded from Git.

## Run Tasks one by one as they consume inputs from previous tasks

Before running `Task_3.ipynb`, restart the kernel, and run all cells. The generated files will be in `product_strategy_output/`:

- `product_analysis.json`
- `solution_design.json`
- `product_strategy.json`
- `product_strategy.xlsx`
