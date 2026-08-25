# NHANES Body Measurement Analysis

An analysis of adult body measurements from the National Health and Nutrition
Examination Survey (NHANES, 2017 to March 2020) using NumPy. The work is
presented as a single Jupyter notebook that reads the data as NumPy matrices,
summarises and compares male and female measurements, and derives common body
shape indicators.

## Contents

| File | Description |
|------|-------------|
| `nhanes-body-analysis.ipynb` | The complete report: code, plots and written discussion. |
| `nhanes_adult_male_bmx_2020.csv` | Body measurements of males aged 18 and over. |
| `nhanes_adult_female_bmx_2020.csv` | Body measurements of females aged 18 and over. |

Each CSV has seven columns: weight (kg), standing height (cm), upper arm length
(cm), upper leg length (cm), arm circumference (cm), hip circumference (cm) and
waist circumference (cm).

## What the notebook does

1. Reads both files into NumPy matrices.
2. Compares male and female weights with histograms and a box plot.
3. Computes location, dispersion and shape statistics for the weights.
4. Adds a body mass index (BMI) column to the female data.
5. Standardises the female measurements (z-scores) and studies the correlations
   between height, weight, waist, hip and BMI with a scatterplot matrix.
6. Computes waist-to-height and waist-to-hip ratios for both sexes and compares
   them.
7. Discusses the strengths and weaknesses of BMI and the two ratios, and inspects
   the individuals with the most extreme BMI values.

## Requirements

- Python 3.10 or newer
- numpy, matplotlib, scipy, pandas, seaborn

Install them with:

```
pip install numpy matplotlib scipy pandas seaborn
```

## Running

Open the notebook in Jupyter and choose **Kernel > Restart & Run All** to
reproduce every result from a clean state.

## Data source

The two CSV excerpts were obtained from
https://github.com/gagolews/teaching-data/tree/master/marek and are based on
public data from the US Centers for Disease Control and Prevention.
