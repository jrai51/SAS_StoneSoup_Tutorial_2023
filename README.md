# Tracking multiple targets with Stone Soup

When two targets pass close to each other, a sensor detection may be consistent with either track. How should the tracker update its estimates when the correct association is uncertain?

I presented this [Jupyter notebook](jpda_tutorial.ipynb) at the [2023 IEEE Sensors Applications Symposium](https://2023.sensorapps.org/tutorials). It introduces **Joint Probabilistic Data Association (JPDA)** using the [Stone Soup](https://stonesoup.readthedocs.io/) tracking framework.

## The simulation

The notebook sets up a two-dimensional tracking scenario with a simulated radar on a fixed platform. The radar measures bearing and range. A motion model predicts where each target should be at the next time step.

## What to follow in the notebook

1. Look at the predicted target states before incorporating the next measurements.
2. Identify which detections could plausibly belong to more than one track.
3. Follow how JPDA weights possible associations when updating each estimate.

## Related work

My later paper, [Real-Time Target Tracking Library in Python](https://doi.org/10.1109/CCECE59415.2024.10667067), examines the computational cost of tracking. This repository contains the Stone Soup teaching example. The separate implementation evaluated in the paper is outside the scope of this tutorial.
