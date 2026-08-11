# LLM Inventory Planning Pipeline

An end to end warehouse replenishment planner that reads messy Excel inventory reports, extracts structured data with an LLM, computes a coverage plan, writes a formatted Excel report, then automatically checks its own output and repairs what failed.

Group project, 2026.

## The interesting part

Most LLM pipelines are extract, compute, output, and hope. The design here adds two stages after generation:

```
load_excel -> extract -> plan -> check ──► all pass? -> END
                          ▲                 │
                          └──── adjust ◄────┘ failures
```

**Checker.** Validates the generated plan across three categories: structural (file exists, all sheets present, planning horizon correct, dates labelled), value accuracy (per SKU days of cover, out of stock date, pallet counts and required delivery dates against an answer key), and business rules.

**Adjuster.** Reads the failures and applies targeted fixes rather than regenerating everything. Structural failures are corrected directly in code, since a wrong horizon is arithmetic and does not need a model. Value errors trigger a focused re-extraction call scoped to the specific field that failed, which is both cheaper and less likely to disturb fields that were already right.

The loop repeats until checks pass. This matters because the failure mode of LLM extraction is not random noise, it is confident misreading of a specific cell, and that is exactly the failure a deterministic checker catches and a second full generation pass does not.

## Pipeline stages

1. Excel extraction from the source inventory and shipments workbook
2. LLM parsing into typed data models
3. Inventory computation: days of cover, stockout dates, required delivery dates, pallet quantities
4. Excel report generation, five styled sheets
5. Requirement checking against the answer key
6. Targeted adjustment and re-check

## Repository layout

```
notebooks/
  dynamic_inventory_planning.ipynb   Full pipeline with the check and adjust loop
  inventory_planner.ipynb            Earlier iteration, planning logic only
data/
  Inventory_and_Shipments_Latest.xlsx   Source workbook
  Test_input_1.xlsx, Test_input_2.xlsx  Held out inputs
outputs/
  Inventory_Plan_Output.xlsx            Generated plan
  Test_output_1.xlsx, Test_output_2.xlsx
```

## Running it

```bash
pip install -r requirements.txt
jupyter lab notebooks/dynamic_inventory_planning.ipynb
```

Set your model API key as an environment variable before running. Keep the source workbook in `data/`.

## Stack

Python, Anthropic Claude, Pydantic, openpyxl, pandas.

## Credit

Group project. The team collaborated across pipeline design, the checking rules and evaluation.
