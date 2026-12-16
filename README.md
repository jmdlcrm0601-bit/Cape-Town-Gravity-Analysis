# Cape Town Gravity Analysis

## Overview

Final project for my Gravimetric Prospecting course, focused on gravity data processing and analysis using Python.

## Methodology

- Gravity data visualization.
- Normal gravity using Somigliana's equation.
- Elevation correction.
- Bouguer correction.
- Regional and residual gravity field separation.
- Polynomial regression (degrees 1–4).

## Python Libraries

- NumPy
- Matplotlib
- Scikit-learn

## Study Area

Cape Town, South Africa.

## Installation and Usage

Install the required libraries:

`pip install -r requirements.txt`

Place `cape-town-survey-absolute.csv` in the project directory.

Run the Python script:

`python Proyecto_gravi_EN.py`

## Results

The script generates 13 plots, including one duplicate of the degree-2 residual field. The 12 unique plots are available in the [results folder](results/).

### Bouguer Gravity Disturbance

![Bouguer Gravity Disturbance](results/bouguer_gravity_disturbance.png)

### Regional Gravity Field (Degree 2)

![Regional Gravity Field](results/regional_field_degree_2.png)

### Residual Gravity Field (Degree 2)

![Residual Gravity Field](results/residual_field_degree_2.png)

### Additional Plots

- [Absolute gravity](results/absolute_gravity.png)
- [Station elevations](results/station_elevations.png)
- [Normal gravity vs. latitude](results/normal_gravity_vs_latitude.png)
- [Normal gravity vs. latitude and height](results/normal_gravity_vs_latitude_and_height.png)
- [Normal gravity at stations](results/normal_gravity_at_stations.png)
- [Gravity disturbance](results/gravity_disturbance.png)
- [Residual field – degree 1](results/residual_field_degree_1.png)
- [Residual field – degree 3](results/residual_field_degree_3.png)
- [Residual field – degree 4](results/residual_field_degree_4.png)


## Author

Juan Manuel de la Cruz — Geophysical Engineering student.

Open to feedback to improve my geophysics and Python skills.
