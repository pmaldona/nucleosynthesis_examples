# Nucleosynthesis — Reaction Network Notebooks

This repository contains Jupyter notebooks that explore reaction network theory using the [pyRN](https://github.com/pmaldona/pyRN) library. The notebooks cover both an astrophysical application (solar fusion) and foundational examples of reactive organizations from first principles.

---

## Notebooks

### `notebooks/Simple_organization_example.ipynb`

An introductory walkthrough of the core concepts of Chemical Organization Theory applied to simple, hand-crafted reaction networks. Four progressive examples illustrate the distinctions between:

- **Closed**: no reaction outside the set can be triggered by its species.
- **Semi-Self-Maintained (SSM)**: every species that is consumed is also produced somewhere in the network (structural condition).
- **Self-Maintained**: there exists a strictly positive flux vector **v** > 0 such that **S v** ≥ 0 for every species (stoichiometric condition).
- **Reactive Organization**: a set that is simultaneously closed and self-maintained.

| Example | Result | Lesson |
|---------|--------|--------|
| `a → 2b`, `b + c → 2a` | Closed, not SSM | `c` is consumed but never produced |
| `a → 2b`, `b + 2c → 2a + c` | Closed, SSM, not self-maintained | SSM is necessary but not sufficient |
| `2a → b`, `b + c → 2a + c` | Organization | Catalytic closure achieves self-maintenance |
| `2a → b`, `b + 2c → a + c`, `→ a` | Organization | Environmental inflow enables self-maintenance |

Each example includes an interactive network visualization built with [pyvis](https://pyvis.readthedocs.io/).

---

### `notebooks/SF3_pyRN_conversion.ipynb`

Loads the Solar Fusion III (SF3) S-factor table, converts each nuclear reaction from compact notation (e.g. `3He(3He,2p)4He`) into the Antimony-like text format expected by `pyRN`, and performs a structural organization analysis. Key steps:

1. Parse the SF3 data file (`reaction_networks/SF3_S-factors.dat`).
2. Convert nuclear notation to `pyRN`-compatible species names.
3. Build and save the reaction network text file.
4. Load the network with `pyRN`, plot the stoichiometric matrix, and display the full network with `pyvis`.
5. Compute semi-self-maintained sets and reactive organizations, first without and then with an H1 inflow reaction.

---

## Getting the Repository

### Option A — Clone with Git (recommended)

If [Git](https://git-scm.com/downloads) is installed, open a terminal and run:

```bash
git clone https://github.com/pmaldona/Nucleosynthesis.git
cd Nucleosynthesis
```

### Option B — Manual download

1. Go to the repository page on GitHub.
2. Click **Code → Download ZIP**.
3. Extract the archive and open the resulting folder.

---

## Setting Up a Virtual Environment

It is strongly recommended to use a virtual environment to isolate the project dependencies.

```bash
# Create the environment (Python 3.10–3.12 recommended)
python -m venv .venv

# Activate it
# macOS / Linux
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

### Install pyRN

`pyRN` is a separate library that must be installed independently. Clone it from its own repository and install it with the visualization extras required by the notebooks:

```bash
git clone https://github.com/pmaldona/pyRN.git
cd pyRN
pip install --upgrade pip setuptools wheel
pip install '.[viz]'
cd ..
```

`[viz]` includes `matplotlib`, `pyvis`, and `seaborn`, which are needed to render the interactive network plots.

For the full optional feature set (simulation, geometry):

```bash
pip install '.[all]'
```

See the [pyRN GitHub repository](https://github.com/pmaldona/pyRN) for platform-specific notes on native dependencies (macOS, Linux, Windows).

### Install Jupyter Notebook

```bash
pip install notebook
```

---

## Running the Notebooks

With the virtual environment active and all dependencies installed, launch Jupyter Notebook from the repository root:

```bash
jupyter notebook
```

Your browser will open the Jupyter file browser. Navigate to `notebooks/` and open any `.ipynb` file. Run cells sequentially with **Shift + Enter**, or use **Cell → Run All** from the menu.

> The notebooks resolve paths relative to the working directory. Always launch Jupyter from the repository root (the folder that contains `notebooks/` and `reaction_networks/`) so that path resolution works correctly.

---

## Repository Structure

```
Nucleosynthesis/
├── notebooks/
│   ├── Simple_organization_example.ipynb   # Organization theory examples
│   └── SF3_pyRN_conversion.ipynb           # Solar Fusion III network analysis
├── reaction_networks/
│   └── SF3_S-factors.dat                   # SF3 S-factor data table
└── README.md
```

---

## pyRN Library

The `pyRN` library is a Python toolkit for reaction network structure analysis and simulation, with a focus on resilience and Chemical Organization Theory.

- **GitHub**: [https://github.com/pmaldona/pyRN](https://github.com/pmaldona/pyRN)
- **Interactive notebooks (Binder)**: [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/pmaldona/pyRN/HEAD?labpath=notebooks)

Full usage examples for each module can be found in the [pyRN notebook folder](https://github.com/pmaldona/pyRN/tree/main/notebooks).
