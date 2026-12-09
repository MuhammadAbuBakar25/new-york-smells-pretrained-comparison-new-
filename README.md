# New York Smells – Pretrained Encoder Comparison

## Overview

This repository contains the pretrained evaluation results and comparative analysis of four encoders on the New York Smells dataset.

The objective is to compare pretrained smell representations across cross-modal retrieval and downstream recognition tasks.

## Evaluated Encoders

1. Transformer
2. CNN
3. MLP
4. SmellPrint

## Evaluation Tasks

- **Cross-Modal Retrieval:** Mean Rank, Median Rank, Recall@5, Recall@10 and Recall@20.
- **Scene Recognition:** Linear probe evaluation.
- **Object Recognition:** Linear probe evaluation.
- **Material Recognition:** Linear probe evaluation.

Recognition metrics include Top-1 Accuracy and Macro Accuracy.

## Repository Contents

| File | Description |
|---|---|
| `New_York_Smells_Comparison.zip` | Excel comparison workbook, CSV tables and visualization graphs. |
| `New_York_Smells_Experiment_Logs.zip` | Experiment logs and execution summary for the 16 evaluations. |
| `New_York_Smells_Comparison.ipynb` | Notebook containing the comparison and results-processing code. |

## Experimental Configuration

- Dataset: New York Smells
- Data split: Object-level
- Feature dimension: 128
- Linear probe epochs: 60
- Pretrained encoders: Four

## Results

The results provide a comparative analysis of the four encoders across retrieval, scene, object and material recognition.

The experiment logs are included for verification, while the comparison ZIP contains the organized metrics and visualizations.

## Important Note

The comparison notebook processes existing experiment logs and generates comparison tables and graphs. It does not retrain the pretrained encoders or independently rerun the original evaluations.

## Original Project

https://github.com/cvondrick/new-york-smells

