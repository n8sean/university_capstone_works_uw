# Breaking the Brain’s Secret Code

University of Washington Department of Physics M.S. Degree Project  
Nathan S. Hicks · Advisor: Prof. Larry Sorensen · June 2019

This repository holds the written report and presentation for Nathan S. Hicks’s University of Washington Department of Physics M.S. Degree Project, completed in June 2019 under advisor Prof. Larry Sorensen.

## Overview

The project looks for pattern-like behavior in voltage recordings from a Utah Electrode Array. The analysis dataset contains 81 of the array’s 100 electrodes, recorded from the right temporal lobe of a male epileptic patient who was awake and at rest. Raw voltages were originally sampled at 30 kHz and later reduced to 1 kHz for the analysis described in the report. With no commanded movements or other labeled activities, the task is to detect structure that is not obvious from the raw time series.

The report first applies classical statistics: time-series plots, moving averages and moving standard deviations, histograms, kernel density estimates, scatter plots, covariance (correlation) matrices, cross-correlations, correlation coefficients, and lag plots. Electrode voltages are treated as normally distributed, which supports that statistical approach. Heatmap plots of the 9×9 electrode grid, with look-up-table transformations chosen to improve contrast and avoid oversaturation, are used to visualize voltages, correlation coefficients, and lag peaks. False-color maps are aimed at human readers; gray-scale maps are intended for later computer-vision work.

The report then adds non-traditional views: animated heatmaps and histograms, time series of cross-correlation lag-peak differences, and point-slope difference plots. Pair-wise covariance matrices of all 81 electrodes show rectangular regions of stronger and weaker correlation. Comparing cross-correlation lag-peak magnitudes at selected lags is used to group more strongly related electrodes, with voltage heatmap frames offered as supporting evidence. The conclusion states that these methods give an increasingly refined view of the 81-electrode voltages, while the future-work section notes that moment-to-moment electrode-to-electrode neural patterns across the array remain elusive and recommends machine-learning and computer-vision analysis of the existing gray-scale heatmaps.

## Documents

| Document | File |
| --- | --- |
| Capstone report (60 pages, June 2019) | [docs/ms-physics-capstone-report-2019.pdf](docs/ms-physics-capstone-report-2019.pdf) |
| Presentation (31 slides, June 07, 2019) | [docs/ms-physics-capstone-presentation-2019.pdf](docs/ms-physics-capstone-presentation-2019.pdf) |

## Layout

```
university_capstone_works_uw/
├── README.md
└── docs/
    ├── ms-physics-capstone-report-2019.pdf
    └── ms-physics-capstone-presentation-2019.pdf
```
