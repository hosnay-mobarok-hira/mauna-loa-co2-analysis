# Mauna Loa Atmospheric CO2 Analysis

A beginner, descriptive analysis in Python and Jupyter Notebook by
Hosnay Mobarok Hira.

![Keeling Curve: weekly CO2 concentration at Mauna Loa since 1958](figures/keeling-curve.png)

## Question

How has weekly atmospheric CO2 at Mauna Loa changed since 1958,
and what seasonal pattern does it show?

## Data

- Source: Scripps CO2 Program, Scripps Institution of Oceanography,
  UC San Diego
- Dataset: `weekly_in_situ_co2_mlo.csv`
- Source URL: https://keelinglabsites.ucsd.edu/websitedataco2/weekly_in_situ_co2_mlo.csv
- Downloaded: 20 December 2026 (copy in this repository re-downloaded
  from the same source and verified on 24 December 2026)
- Observations: 3,508
- Date range: 1958-03-29 to 2026-11-28
- Unit: parts per million (ppm)
- Licence: CC BY 4.0 (see `NOTICE.md`)
- SHA-256 of the CSV in this repository:
  `ed6073aec1429c4ddaac084040125259bcc6bd9a505548c27f5234457adea42b`

## Cleaning

- The notebook reads the file line by line and keeps only lines that
  match a `YYYY-MM-DD, value` pattern, which skips the header text.
- Dates are parsed with `pandas.to_datetime` and set as the index,
  sorted in increasing order.
- Missing values are coded as -99.99 in the source file; the notebook
  converts negative values to `NaN`. In this copy there are no
  missing-value codes, so the missing-value count is 0.
- Duplicate dates: 0.
- Rows before cleaning: 3,508. Rows after cleaning: 3,508.
- No rows were deleted and no values were interpolated.
- Some weeks are absent from the source record itself, especially in
  the early years; for example, 2022-12-03 and 2022-12-10 are absent
  around the 2022 Mauna Loa eruption period, and the record resumes
  on 2022-12-17. These gaps are left as they are.

## Method

- Keeling Curve plot of the weekly observations.
- 52-week centred moving average (`rolling(window=52, center=True,
  min_periods=26)`) as the slow trend; the seasonal component is the
  weekly value minus this trend, averaged by calendar month.
- Quadratic trend model `trend(t) = a + b (t - 1958) + c (t - 1958)^2`,
  where `t` is the decimal year, fitted with `numpy.polyfit` to the
  moving-average trend.

## Results

- The seasonal component peaks in **May** (+3.07 ppm on average) and
  reaches its minimum in **October** (-3.21 ppm), a peak-to-trough
  amplitude of about **6.27 ppm**.
- The fitted growth rate rises from about **0.72 ppm/year** in 1958
  to about **2.56 ppm/year** in 2025.
- The quadratic model gives about **424.57 ppm** at the end of 2025.

![Seasonal component after removing the slow trend](figures/seasonal-component.png)

![Keeling Curve, trend and quadratic model](figures/quadratic-model.png)

## How to run

Install the tested package versions:

```bash
pip install -r requirements.txt
```

Then open `notebooks/mauna-loa-co2-analysis.ipynb` in Jupyter
Notebook and run all cells from the top. The notebook reads the
local copy at `data/weekly_in_situ_co2_mlo.csv`; if that file is
missing, it downloads the dataset from the source URL above.

Tested on 24 December 2026 with Python 3.12.3, pandas 2.1.4,
NumPy 1.26.4 and Matplotlib 3.6.3. A fresh run reproduced the
results above exactly.

## Limitations

- Descriptive only; no causal claim.
- One station, not a global average.
- A quadratic fit is not a physical model or a reliable forecast.
- The centred moving average cannot use the same window at both ends,
  and it averages over rows, so absent weeks make the window span
  slightly more than one calendar year in places.
- Source data may be revised after recalibration of standard gases.

## Licence and attribution

Code and original writing: MIT License (see `LICENSE`).
Data: Scripps Institution of Oceanography at UC San Diego, CC BY 4.0
(see `NOTICE.md`).

## Acknowledgements

This notebook was prepared as coursework for the FUN Inria
Reproducible Research course (Course One), with AI assistance for
code structure and wording. The analysis choices and interpretation
are the author's.
