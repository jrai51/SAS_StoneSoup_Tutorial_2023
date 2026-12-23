# Tracking multiple targets with Stone Soup

When two targets pass close to each other, a sensor detection may be consistent with either track. How should the tracker update its estimates when the correct association is uncertain?

I presented this [Jupyter notebook](jpda_tutorial.ipynb) at the [2023 IEEE Sensors Applications Symposium](https://2023.sensorapps.org/tutorials). It introduces **Joint Probabilistic Data Association (JPDA)** using the [Stone Soup](https://stonesoup.readthedocs.io/) tracking framework.

![Simulated radar measurements, clutter, ground truth and estimated tracks over 120 time steps](jpda-tracks.png)

*Saved output from the tutorial. Blue circles show radar measurements and yellow markers show clutter. The coloured tracks trace the estimated positions of individual targets.*

## How the tracker works

1. A fixed radar measures bearing and range over 120 time steps. A constant-velocity model predicts each target’s next position.
2. JPDA assigns probabilities to plausible measurement associations. An extended Kalman update incorporates the radar observations into the state estimates.
3. The notebook compares tracks with ground truth using Optimal Subpattern Assignment (OSPA) distance and Single Integrated Air Picture (SIAP) position and velocity metrics.

## Explore the example

Open the [notebook with saved outputs](jpda_tutorial.ipynb) to inspect the plots without installing anything. To rerun the simulation, use a Python environment with Jupyter, NumPy, Matplotlib and Stone Soup. Run the cells in order. The notebook sets both random seeds to `667` and uses the Stone Soup APIs available in 2023. The original package versions were not pinned.

## Related work

My later paper, [Real-Time Target Tracking Library in Python](https://doi.org/10.1109/CCECE59415.2024.10667067), examines the computational cost of tracking. This repository contains the Stone Soup teaching example. The separate implementation evaluated in the paper is outside the scope of this tutorial.
