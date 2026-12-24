# Project Overview

Developed and evaluated batch and streaming classification pipelines across four image datasets, comparing Gaussian and sparse random projections for dimensionality reduction. Benchmarked six classifiers to assess trade-offs between predictive performance, training time, and model memory usage, implementing incremental learning and memory-efficient evaluation.

# Running the Experiments

This document provides instructions for running the project notebook in Google Colab, including both offline and online experiments.

## 1. Environment Setup

Before running the notebook, make sure the execution environment is configured according to the dependencies specified in `requirements.txt`.

## 2. Running the Entire Notebook

To execute the entire notebook in Google Colab:

1. Open the notebook in Google Colab.
2. Configure the runtime environment as described in `requirements.txt`.
3. Click **Runtime → Run all**.

**Note:** Running the entire notebook may take approximately 2.5 hours.

## 3. Running Specific Experiments

If you only want to execute specific experiments, follow the instructions below.

### Step 1: Run the Required Setup

1. Locate the section titled **"הכנה נדרשת" (Required Setup)**.
2. Execute all cells sequentially, starting from this section and stopping before **"ניסויי אופליין" (Offline Experiments)**.

### Step 2: Run Offline or Online Experiments

#### Option A: Offline Experiments

1. Locate the **"ניסויי אופליין" (Offline Experiments)** section.
2. Execute all cells from this section up to **"כעת נריץ את ניסויי האופליין" (Running the Offline Experiments)**.
3. To run a specific offline experiment, execute:

```python
run_offline_experiment_on_dataset_and_model(
    dataset_name,
    model_name,
    dims_for_experiments
)
```

**Parameters:**
- `dataset_name`: The dataset used for the experiment.
- `model_name`: The machine learning model used for the experiment.
- `dims_for_experiments`: The dimensions used for the experiment.

#### Option B: Online Experiments

1. Locate the **"ניסויי אונליין" (Online Experiments)** section.
2. Execute all cells from this section up to **"כעת נריץ את ניסויי האופליין"**.
3. To run a specific online experiment, execute:

```python
run_online_experiment_on_dataset_and_model(
    dataset_name,
    model_name,
    dims_for_experiments
)
```

**Parameters:**
- `dataset_name`: The dataset used for the experiment.
- `model_name`: The machine learning model used for the experiment.
- `dims_for_experiments`: The dimensions used for the experiment.

> **Verification note:** The original instructions refer to an offline-experiments heading in the online-experiments section as well. Check this heading against the notebook before publishing.
