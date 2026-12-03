# Agentic Workspace for Battery Degradation Research

Dec 3, 2026 · Source: [Claude Doc](https://claude.ai/artifact/VdLNHX9AFNoRUaKWQtDjdx)

Run the project like a lab: one shared workspace, strict data rules, a few specialised agents, and you as PI reviewing at fixed checkpoints. The setup covers experiments, physics simulations and data-driven ML in one place, so every result can be traced back to its raw data and sources.

## Workspace structure

Keep everything in one project folder under version control: git for code and text, DVC or similar for large data files.

```text
battery-degradation/
├── PROJECT.md            ← project brief every agent reads first
├── references/
│   ├── papers/           ← PDFs
│   └── notes/            ← one structured note per paper (claims, methods, conditions, numbers)
├── data/
│   ├── raw/              ← experimental + simulation outputs, READ-ONLY
│   ├── processed/        ← cleaned, unit-checked, produced by scripts only
│   └── metadata/         ← cell IDs, chemistry, protocols, temperature, C-rates, dates
├── simulations/          ← model configs (e.g., PyBaMM), parameter sets, run logs
├── ml/                   ← features, splits, models, experiment tracking (e.g., MLflow)
├── analysis/             ← scripts and notebooks producing figures and tables
└── logbook/              ← dated decision log: what changed, why, result
```

`PROJECT.md` is the most important file: the handbook every agent starts from. It should hold:

- Research questions and hypotheses
- Cell chemistry, formats and test conditions
- Naming conventions and units (e.g., capacity in Ah, temperature in °C, cycle index starting at 1)
- Definitions: state of health, end-of-life threshold, which capacity measurement counts
- Rules for what agents may and may not do (see Rules for agents)

## Data rules that protect the science

These rules keep every number traceable and every ML result honest.

- **Raw data is never edited.** Every processed file comes from a script that can be rerun from raw.
- **Every dataset has metadata.** A result without cell ID, protocol and temperature is unusable.
- **Provenance on every number.** Each figure or table records the script and data version that produced it.
- **Split by cell, not by cycle.** For ML, cycles from one cell never appear in both training and test sets. This leakage is a classic mistake in battery degradation studies, and agents will make it unless told not to.
- **Automatic physical sanity checks.** Capacity stays within tolerance of nominal, coulombic efficiency stays plausible, and resistance doesn't fall sharply without an explanation.

## Agent roles

Start with one general agent playing these roles one at a time. Split them into separate agents only when one role keeps getting in the way of another.

| Agent | Job | Access | Delivers |
| --- | --- | --- | --- |
| Literature | Read papers; extract mechanisms, conditions and reported values | Read `references/` | Structured notes with page/figure citations; "not reported" when missing |
| Data curator | Ingest new cycler/EIS files, standardise, validate | Read `raw/`, write `processed/` | Cleaned data + validation report (what failed, what was excluded, why) |
| Simulation | Set up and run physics models, fit parameters | Write `simulations/` | Runs with configs logged; comparison with experiments |
| ML | Features, models, evaluation | Read `processed/`, write `ml/` | Results with cell-level splits, baselines, uncertainty |
| Reviewer | Check another agent's output without seeing how it was produced | Read-only everywhere | Problem list: leakage, unit errors, unsupported claims |

## Workflow loop

Agents run each step; you check at two points.

```mermaid
flowchart LR
    A["Ingest and validate<br/>(Data curator agent)"] -->|"checkpoint 1: you check the validation report"| B["Update literature notes<br/>(Literature agent)"]
    B --> C["Run matching simulations<br/>(Simulation agent)"]
    C --> D["Train and evaluate ML<br/>(ML agent, vs a baseline)"]
    D --> E["Review results<br/>(Reviewer agent)"]
    E --> F["Decide and log<br/>(You, as PI: checkpoint 2)"]
    F -->|"next experiment batch"| A
```

Each new experimental batch runs through the loop once. Agents work largely unsupervised between your two checkpoints, and every change and decision goes into `logbook/`.

## Rules for agents

Put these in `PROJECT.md` so every agent reads them before starting.

- Never modify `data/raw/`.
- Never report a number without its source file or citation.
- Write "unknown" rather than estimating missing parameters; list any assumed values separately.
- Always compare ML models against a simple baseline, such as linear capacity fade or an empirical model.
- Stop and ask before deleting data, changing definitions in `PROJECT.md`, or rerunning large simulation batches.

## How to start

Roll out in three stages, testing each one against results you already know.

1. **Week 1:** Set up the folder structure and write `PROJECT.md`. Have the literature agent build notes for your 10–20 core papers, and check a few against your own reading.
2. **Week 2:** Run the data curator on one existing dataset you know well. Compare its validation report with what you already know is wrong or odd in that data.
3. **Week 3 onwards:** Add the simulation and ML roles one at a time, each tested against results you've already produced by hand.

**Tooling.** The simplest setup is a coding agent such as Claude Code working directly in the project folder. It can read the files, run Python (PyBaMM, scikit-learn) and keep everything in git. Add Zotero or a similar reference manager for papers, and MLflow for experiment tracking once you're running many models.
