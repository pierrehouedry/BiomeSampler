## BiomeSampler

[![Methods in Ecology and Evolution](https://img.shields.io/badge/Methods%20in%20Ecology%20and%20Evolution-paper-1f6f43)](https://doi.org/10.1111/2041-210x.70223)
[![DOI](https://img.shields.io/badge/DOI-10.1111%2F2041--210x.70223-blue)](https://doi.org/10.1111/2041-210x.70223)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Implementation of the paper **"A conceptual framework for revealing rare bacterial species
in the gut microbiome through guided data transformation:
Beyond enterotypes"** (Methods in Ecology and Evolution), by David Martin, Pierre Houedry, Anne Cuzol, Frédéric Derbré and Valérie Monbet. The package provides functions and classes for synthetic data generation, clustering, residual estimation and simulation experiments. 
If you build on this work, please cite the paper.

## Installation

Requires Python 3.12 or later.

```bash
git clone https://github.com/pierrehouedry/BiomeSampler.git
cd BiomeSampler
pip install .
```

## Data

The `data/` folder contains the dataset used in the paper:
- `data/X.csv`: abundances of 606 bacterial species (columns) for 396 samples (rows);
- `data/Y.csv`: the label of each sample, `Health` (248) or `Irritable Bowel Syndrome` (148).

## Usage

### Importing the Package

```python
from BiomeSampler import Simulator, estimate_n_clusters, estimate_residuals
```

### Simulating Synthetic Data

#### Step 1: Initialize the Simulator

Load your original data from a CSV file where rows represent samples and columns represent features. The first column must contain the sample identifiers.

```python
original_data_path = 'path/to/your/data.csv'
output_path = 'path/to/save/results'
simulator = Simulator(original_data_path, output_path)
```

#### Step 2: Run the Simulation

Generate synthetic datasets using the simulation method.

```python
n_samples = 100       # Number of synthetic samples to generate
n_experiments = 10    # Number of simulation experiments to run
display = True        # Display progress and metrics
experiments, metrics_list, metrics_mean = simulator.simulation(n_samples, n_experiments, display)
```
#### Step 3: Access the results

- `experiments`: list of DataFrames containing the synthetic samples of each experiment;
- `metrics_list`: list of dictionaries with the metrics of each experiment;
- `metrics_mean`: dictionary with the average metrics across all experiments.

The synthetic samples are also saved as CSV files in `output_path/Sampling/`.

### Estimating Optimal Number of Clusters
Determine the optimal number of clusters using silhouette scores.

```python
data_path = 'path/to/your/data.csv'
n_min = 2    # Minimum number of clusters
n_max = 10   # Maximum number of clusters
silhouette_scores = estimate_n_clusters(data_path, n_min, n_max)
```

### Estimating Residuals

Estimate residuals based on Bray-Curtis distances and optional CLR transformation.

```python
data_path = 'path/to/your/data.csv'
n_clusters = 3
result_path = 'path/to/save/results'
clr_transform = False  # Set to True to apply CLR transformation
residuals = estimate_residuals(data_path, n_clusters, result_path, clr_transform)
```

## Citation

```bibtex
@article{martin_biomesampler,
  title   = {A conceptual framework for revealing rare bacterial species in the gut microbiome through guided data transformation: Beyond enterotypes},
  author  = {Martin, David and Houedry, Pierre and Cuzol, Anne and Derbr{\'e}, Fr{\'e}d{\'e}ric and Monbet, Val{\'e}rie},
  journal = {Methods in Ecology and Evolution},
  doi     = {10.1111/2041-210x.70223}
}
```

## License

This project is licensed under the MIT License (see [LICENSE](LICENSE)).
