# Flow Matching and MeanFlow on Toy Datasets

This repository contains my report, data files, and result images for a university assignment on Flow Matching and MeanFlow.

The project uses simple toy datasets to study how a generative model can learn to move from random noise to data. I tested the method on circles, swiss roll, and Gaussian datasets, and compared how different settings affect the final samples.

This public version only includes the report, data, and results. The implementation code is not included.

## Project Overview

The aim of this project was to understand Flow Matching through small experiments.

Flow Matching starts from random noise and learns how to move it towards the data distribution. In this assignment, I trained models on simple 2D and high-dimensional toy datasets, then compared the generated samples.

I also tested MeanFlow, which is related to faster sampling. Instead of using many sampling steps, MeanFlow tries to generate reasonable samples using one or only a few steps.

The experiments used three datasets:

- Circles
- Swiss Roll
- Gaussians

The datasets were tested in:

- 2D
- 8D
- 32D

## Repository Structure

```text
.
├── data/
│   └── *.npz
├── report/
│   └── report.pdf
├── results/
│   └── experiment result images
└── README.md
```

## Folders

### `data/`

This folder contains the `.npz` files used in the experiments.

These files store the toy datasets as NumPy arrays. They are data files, not trained models.

### `report/`

This folder contains the final assignment report.

The report explains the method, experiment setup, results, and analysis.

### `results/`

This folder contains the main result images from the assignment.

It includes dataset visualisations, generated samples, comparison plots, MeanFlow results, sampling efficiency results, and loss curves.

## Experiments

### 1. Warm-up: Dataset Visualisation

In the first part, I visualised the toy datasets in low-dimensional and high-dimensional settings.

The goal was to check whether the original dataset structure was still visible after projecting higher-dimensional data back to 2D.

### 2. Flow Matching Parameterisation

This part compared different prediction and loss combinations:

- x-prediction with x-loss
- x-prediction with v-loss
- v-prediction with x-loss
- v-prediction with v-loss

The goal was to see which combinations worked better across different datasets and dimensions.

### 3. High-Dimensional Experiments

This part tested how Flow Matching behaves when the data dimension increases.

I compared results for:

- D = 2
- D = 8
- D = 32

The main focus was to see which methods stayed stable in higher dimensions and which ones became worse.

### 4. Rescuing v-Prediction

This part focused on v-prediction.

In my experiments, v-prediction became more difficult in higher-dimensional settings. I tested whether changing the model or training setup could improve the results.

### 5. MeanFlow

This part tested MeanFlow for one-step and few-step generation.

Standard Flow Matching usually needs many Euler sampling steps. MeanFlow tries to reduce this number and still keep reasonable sample quality.

I compared results using:

- 1 step
- 2 steps
- 5 steps

### 6. Sampling Efficiency

This part compared sample quality using different numbers of sampling steps.

The goal was to understand the trade-off between speed and quality. Fewer steps are faster, but they can also reduce sample quality.

## Main Results

The main result images are stored in the `results/` folder.

The results include:

- Dataset visualisations
- Flow Matching samples
- Parameterisation comparisons
- v-prediction experiments
- MeanFlow samples
- Sampling efficiency comparisons
- Training loss curves

## Main Takeaways

My main observations were:

- Flow Matching worked well on simple toy datasets.
- The prediction target and loss function had a clear effect on the results.
- x-prediction was more stable in higher-dimensional experiments.
- v-prediction became harder when the dimension increased.
- MeanFlow reduced the number of sampling steps, but the samples could become smoother.
- A lower loss did not always mean better-looking samples.

## Report

The full report is available in the `report/` folder.

```text
report/report.pdf
```

Change this path if your report file has a different name.

## Results

The generated plots and experiment outputs are available in the `results/` folder.

## Notes

This repository is a public summary of the assignment.

The implementation code is not included in this public version.

## Topics

- Flow Matching
- MeanFlow
- Diffusion Models
- Generative Modelling
- Toy Datasets
- Sampling Efficiency
- Machine Learning