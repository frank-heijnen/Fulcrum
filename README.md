# Fulcrum

Optimizing the interest rate overlay of an LDI portfolio under the Wet toekomst pensioenen. The protection return owed to each cohort is theoretical, but must be earned with real instruments. Treated as a portfolio optimization problem, extending the Merton model apart from equity risk with mismatch (i.e. cash drag & spread) risk.

## Setup

Use Python 3.13. From the repository root, create and activate a virtual environment:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

On Windows, activate the environment with `.venv\Scripts\Activate.ps1` in PowerShell instead.

With the virtual environment activated, run `python -m pip install -r requirements.txt` from the repository root to install the required packages.

Open the repository in VS Code with the Python and Jupyter extensions installed. Open a notebook in `Output/` and select `.venv` as its Python kernel.

## Code structure

- `Data/`: Bloomberg and alternative data sources for calibrating swap spread process and determination of historical cash drag
- `Docs/`: academic papers, Excel thesis planning, Powerpoint thesis (most recent) update
- `Model/Utility_functions.py`: CRRA utility and inverse utility.
- `Model/Numerical_methods.py`: numerical helper functions and the backward-induction solver.
- `Output/`: notebooks for parameters, experiments, validation and figures.
