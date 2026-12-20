# Agentic DraCor – Evaluation Documentation (JCLS CDA Special Issue)

This directory contains the documentation, curated benchmark data, scripts, and experimental results accompanying the article

> **Agentic DraCor. Implementing and Evaluating MCP-Enabled Tool-Use for Humanities Data**  
> Peer Trilcke, Ingo Börner, Henny Sluyter-Gäthje, Daniil Skorinkin, Frank Fischer, Carsten Milling  
> *Journal of Computational Literary Studies* 6 (2), 2027: Special Issue “Computational Drama Analysis”. https://doi.org/10.48694/jcls.6215

---

## How to cite

Please cite the article (see above). To cite this documentation specifically:

Trilcke, P., Börner, I., Sluyter-Gäthje, H., Skorinkin, D., Fischer, F., & Milling, C. (2027).
dracor-mcp-evaluation: Documentation and Data for “Agentic DraCor” (Version v1.0.0) [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.25464046

This archived version corresponds to the tag `v1.0.0` of https://github.com/dracor-org/dracor-mcp-evaluation.

---

## Structure of this folder

The folder is organized along the logical structure of the article:

- `chapter_01_introduction/` — documented example interactions
- `chapter_04_manual_evaluation/` — manual (phenomenological) evaluation experiments
- `chapter_05_automated_evaluation/` — automated evaluation pipeline, curated benchmarks, and results

Each chapter folder contains documentation and artefacts relevant to the corresponding section of the paper.

---

## Manual Evaluation ([chapter_04_manual_evaluation](chapter_04_manual_evaluation))

This section documents the **manual evaluation (manuEva)** experiments conducted via the Claude Desktop interface with a locally running DraCor MCP server.

It includes:
- Markdown transcripts of documented interactions
- Commentary notes by the researchers
- References to the evaluation criteria used in the paper (answer correctness, tool-call efficiency, tool-use reliability)

These materials form the empirical basis for Section 4 of the article.

---

## Automated Evaluation ([chapter_05_automated_evaluation](chapter_05_automated_evaluation))

This section contains the full documentation of the **automated evaluation pipeline (autoEva)** described in Section 5.

### Automated Evaluation Contents

- `scripts/`  
  Python scripts used to run the evaluation, collect model responses, and compute metrics.

- `curated_data/`  
  Manually curated benchmark data used for evaluation, including:
  - gold-standard answers
  - lists of valid tools per task
  - reference tool chains
  - expected optimal tool-chain lengths

- `results/`  
  Model outputs for the two tested LLMs (Claude Sonnet-4, Haiku-4-5).

- `results_validated/`  
  Validated tool chains and efficiency metrics (Tool-Call Complexity, Absurdity, Error Rate) per run for the two tested LLMs (Claude Sonnet-4, Haiku-4-5). Basis for Section 5.2.2.

- `results_analysed/`  
  Aggregated analysis results derived from `results/` and `results_validated/`. Corresponds to Sections 5.2.1 (correctness) and 5.2.3 (reliability, Gini impurity).
  - `results_analysed/tables/` — tabular data used for the evaluation
  - `results_analysed/images/` — plots and diagrams used in the article

- `notebooks/`  
  Evaluation and validation notebooks used during analysis.

## Full structure outline:

```text
2026-JCLS-CDA-Documentation/
├── README.md
├── chapter_01_introduction/
│   └── 0_DraCor-MCP-Paper_2025-07.md
├── chapter_04_manual_evaluation/
│   ├── documentation/
│   │   ├── *.md (interaction transcripts + researcher notes)
│   │   └── *.html (exported artifacts produced during some runs)
│   └── notebook/
│       └── MCP-Evaluation_Paper-Version.ipynb
└── chapter_05_automated_evaluation/
    ├── README.md
    ├── pyproject.toml
    ├── uv.lock
    ├── scripts/
    │   ├── automatic_prompting.py
    │   └── test.py
    ├── curated_data/
    │   ├── autoEva_correct-answers.csv
    │   ├── autoEva_possible-tools.csv
    │   ├── autoEva_reference-tool-chains.json
    │   └── autoEva_expected-tool-chain-length.json
    ├── results/
    │   ├── sonnet-4/
    │   │   ├── raw/ (full model responses)
    │   │   ├── extracted/ (structured info extracted from responses)
    │   │   └── documentation/ (run logs)
    │   └── haiku-4-5/
    │       ├── raw/
    │       ├── extracted/
    │       └── documentation/
    ├── results_validated/
    │   ├── sonnet-4/ (validated tool-chains / efficiency metrics per run)
    │   └── haiku-4-5/
    ├── results_analysed/
    │   ├── tables/ (aggregated CSV tables for analysis)
    │   └── images/ (exported plots/figures used for reporting)
    └── notebooks/
        ├── Automatic_MCP_Eval.ipynb
        ├── Validate_Tool_Chains.ipynb
        └── Analyse_Responses.ipynb
```

---

## Scope and limitations

These materials are **not intended as a general-purpose MCP benchmarking framework**.  
They document a concrete experimental setup tied to:

- specific versions of the DraCor MCP server
- specific versions of Anthropic models
- a defined set of research-oriented prompts

Due to rapid changes in LLM tooling, exact reproduction may require version alignment, which is discussed in the article.

---

## License

Code (scripts, notebooks, `pyproject.toml`, `uv.lock`) is released under the MIT License; all documentation, data, results, and figures under the Creative Commons Attribution 4.0 International License (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.

