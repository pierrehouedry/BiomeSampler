## BiomeSampler

Implementation of the paper **"A conceptual framework for revealing rare bacterial species
in the gut microbiome through guided data transformation:
Beyond enterotypes"** (accepted to Methods in Ecology and Evolution). The package provides a comprehensive set of functions and classes to perform synthetic data generation, clustering, residual estimation, and simulation experiments on datasets. The datas for IBD are available in this repository.

- Paper: [A conceptual framework for revealing rare bacterial species
in the gut microbiome through guided data transformation](https://besjournals.onlinelibrary.wiley.com/doi/epdf/10.1111/2041-210x.70223)
- If you build on this work, please cite the paper above.

## Installation

```python
git clone https://github.com/PierreHouedry/BiomeSampler.git
cd BiomeSampler
pip install -r requirements.txt`
``` 

## Usage

### Importing the Package

```python
from BiomeSampler import Simulator, estimate_n_clusters, estimate_residuals
```

### Simulating Synthetic Data

#### Step 1: Initialize the Simulator

Load your original data from a CSV file where rows represent samples and columns represent features.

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

    experiments: List of DataFrames containing synthetic samples for each experiment.
    metrics_list: List of dictionaries with metrics for each experiment.
    metrics_mean: Dictionary with average metrics across all experiments.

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

## License

This project is licensed under the MIT License.



