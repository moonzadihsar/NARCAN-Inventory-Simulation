# Fair and Efficient Naloxone Allocation Using Inventory Optimization and Reinforcement Learning

This repository presents a healthcare operations project on naloxone distribution across multiple facilities under uncertain demand. The project develops and evaluates replenishment and lateral transshipment policies using simulation and reinforcement learning, with the goal of improving service levels and reducing unmet demand in a life-critical setting.

## Project Overview

Naloxone is a life-saving medication used to reverse opioid overdoses, but limited inventory and uneven demand can lead to shortages across facilities. This project develops a decision-support framework for allocating naloxone efficiently across a network of facilities.

The main goals of the project are to:

- model facility-level naloxone demand over time
- simulate replenishment and transshipment decisions in a multi-facility system
- compare alternative inventory and sharing policies
- evaluate tradeoffs between cost, fill rate, and fairness-related performance

## Main Contributions

- Developed a multi-facility inventory simulation environment for naloxone allocation
- Modeled replenishment and lateral transshipment decisions under uncertain demand
- Evaluated policy performance using operational and service-level metrics
- Implemented reinforcement learning-based decision policies and benchmark comparisons
- Studied how improved allocation can reduce unmet demand in a public health setting

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
├── src/
│   ├── environment.py
│   ├── train.py
│   ├── evaluate.py
│   ├── preprocessing.py
│   ├── utils.py
│   └── policies/
├── notebooks/
│   └── exploratory_analysis.ipynb
├── results/
│   ├── figures/
│   └── tables/
└── models/
```

Adjust the structure above if your current file layout is slightly different.

## Methods

This project uses a simulation-based inventory framework in which each facility faces time-varying naloxone demand. Facilities can replenish inventory and, depending on the policy setting, share stock through lateral transshipment.

The project supports evaluation of multiple policy settings, including:

- replenishment-only policies
- transshipment-only policies
- joint replenishment and transshipment policies
- heuristic benchmark policies
- reinforcement learning-based policies

Depending on the experiment, objectives may include:

- minimizing operational cost
- improving fill rate
- reducing shortage or unmet demand
- reducing disparity in service across facilities

## Data

The project uses facility-level time-series demand data derived from overdose-related indicators. Depending on data availability and sharing restrictions, full raw data may not be included in this repository.

### Data notes

- `data/raw/` contains original inputs if shareable
- `data/processed/` contains cleaned or transformed inputs used by the simulator
- if data cannot be shared publicly, include a sample dataset or describe the required format in `data/README.md`

Expected input data may include:

- facility identifiers
- timestamps
- demand observations
- lead times
- travel or transshipment costs
- location or distance information
- inventory parameters

## Installation

Create a Python environment and install the required packages.

### Using pip

```bash
pip install -r requirements.txt
```

### Using conda

```bash
conda create -n naloxone python=3.10
conda activate naloxone
pip install -r requirements.txt
```

## Requirements

Typical dependencies include:

- numpy
- pandas
- matplotlib
- scipy
- torch
- gymnasium
- stable-baselines3

Exact versions can be listed in `requirements.txt`.

## How to Run

### 1. Preprocess data

```bash
python src/preprocessing.py
```

### 2. Train a model

```bash
python src/train.py
```

### 3. Evaluate a model or policy

```bash
python src/evaluate.py
```

If your scripts use configuration files or command-line arguments, document them here. For example:

```bash
python src/train.py --config configs/train_config.yaml
python src/evaluate.py --model models/best_model.zip
```

## Outputs

Typical outputs from the project may include:

- trained policy models
- cost summaries
- fill rate results
- shortage or unmet demand statistics
- facility-level service comparisons
- plots and tables for analysis

Generated results can be stored in:

- `results/figures/`
- `results/tables/`
- `models/`

## Evaluation Metrics

The project may report one or more of the following metrics:

- total operational cost
- holding cost
- ordering cost
- transshipment cost
- shortage cost
- fill rate
- unmet demand
- service-level disparity across facilities

## Example Research Questions

This repository can be used to study questions such as:

- When does lateral transshipment improve naloxone availability?
- How do replenishment and sharing policies compare under uncertain demand?
- What is the cost-service tradeoff of more responsive allocation?
- Can learning-based policies outperform standard heuristics?
- How do different policies affect equity across facilities?

## Reproducibility

To improve reproducibility:

- set random seeds where applicable
- record training and evaluation configurations
- keep package versions fixed in `requirements.txt`
- document all major assumptions in code comments or a methods note

## Notes and Limitations

- Full raw data may not be publicly shareable
- Results may depend on preprocessing choices, simulation assumptions, and policy parameters
- This repository is intended as a research codebase rather than a production software package

## Citation

If this repository supports a paper, add the citation here.

Example:

```bibtex
@article{yourpaper2026,
  title={Fair and Efficient Naloxone Allocation with Replenishment and Lateral Transshipment},
  author={Author Name and Author Name},
  journal={Journal Name},
  year={2026}
}
```

## Contact

For questions about the repository or the underlying research, please contact:

Rashid Anzoom  
PhD Candidate, Industrial Engineering  
University of Illinois Urbana-Champaign

## License

Add a license if you want others to reuse the code. For example:

MIT License
