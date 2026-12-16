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

The script generates 13 plots, including one duplicate of the degree-2 residual field. The main results and additional plots are shown below.

### Bouguer Gravity Disturbance

![Bouguer Gravity Disturbance](Bouguer%20gravity%20disturbance.png)

### Regional Gravity Field (Degree 2)

![Regional Gravity Field](Regional%20Bouguer%20gravity%20disturbance%20%28degree%202%20polynomial%29.png)

### Residual Gravity Field (Degree 2)

![Residual Gravity Field](Residual%20Bouguer%20gravity%20disturbance%20%28degree%202%20polynomial%29.png)

### Additional Plots

- [Absolute gravity](Absolute_gravity.png)
- [Station elevations](Station%20elevations.png)
- [Normal gravity vs. latitude](Normal%20gravity%20as%20a%20function%20of%20latitude.png)
- [Normal gravity vs. latitude and height](Normal%20gravity%20as%20a%20function%20of%20latitude%20and%20height.png)
- [Normal gravity at stations](Normal%20gravity%20at%20the%20stations.png)
- [Gravity disturbance](Difference%20between%20observed%20and%20normal%20gravity.png)
- [Residual field – degree 1](Residual%201.png)
- [Residual field – degree 2 (duplicate)](Residual%202.png)
- [Residual field – degree 3](Residual%203.png)
- [Residual field – degree 4](Residual%204.png)



## Author

Juan Manuel de la Cruz — Geophysical Engineering student.

Open to feedback to improve my geophysics and Python skills.
