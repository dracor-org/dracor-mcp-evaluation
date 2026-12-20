# Automated Evaluation of the DraCor MCP Server 

The following models were evaluated:
* Claude Sonnet 4 (`claude-sonnet-4-20250514`)
* Claude Haiku 4.5 (`claude-haiku-4-5-20251001`)


The script `automatic_prompting.py` in the `scripts` folder was used to perform requests and record the responses. An Anthropic API key is necessary to execute the script.  
Set the environment variable `ANTHROPIC_API_KEY`. Dependencies are specified in `pyproject.toml`/`uv.lock` (e.g. `uv run python scripts/automatic_prompting.py --help`). `scripts/test.py` performs a single test request.  
The responses of the runs can be found in `results`. For each model, the raw responses are saved in `raw`, the structured responses are saved in `extracted` and the documentation of the runs are saved in `documentation`.

The notebook `Validate_Tool_Chains.ipynb` in the `notebooks` folder was used to evaluate the Tool-Call Efficiency metrics (Section 5.2.2). 

In the folder `results_validated` for each model, the evaluated extracted responses are saved:
* `tool_path_length_difference` indicates the Tool-Call Complexity
* `absurd_tool_ratio` indicates the Tool-Call Absurdity
* `tool_error_rate` indicates the Tool-Call Error Rate


The notebook `Analyse_Responses.ipynb` in the `notebooks` folder was used to analyse the validated results (correctness, Section 5.2.1; reliability/Gini impurity, Section 5.2.3). Outputs are written to `results_analysed/`.




