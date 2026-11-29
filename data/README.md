# Dataset Documentation

## Dataset Source

- Dataset Name: Student Performance
- Repository: UCI Machine Learning Repository
- Creator: Paulo Cortez
- Source: https://archive.ics.uci.edu/dataset/320/student+performance
- DOI: https://doi.org/10.24432/C5TG7T
- License: Creative Commons Attribution 4.0 International (CC BY 4.0)

## Dataset Description

The dataset contains academic, demographic, social, and school-related information collected from students attending two Portuguese secondary schools.

## Raw Data

| File | Subject |
| --- | --- |
| `student-mat.csv` | Mathematics |
| `student-por.csv` | Portuguese Language |

## Target Variable

`G3` represents the final academic grade, ranging from 0 to 20.

The primary objective is to predict G3 using supervised machine learning regression models.

## Experimental Design

- Experiment A: Prediction with previous grades (G1 and G2).
- Experiment B: Prediction without previous grades (G1 and G2).

The Mathematics dataset will be used for the initial experiments.

## Data Processing

- `raw/`: Original datasets without modifications.
- `processed/`: Cleaned and processed datasets generated during the project.

## Citation

Cortez, P. (2008). Student Performance [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG7T.
