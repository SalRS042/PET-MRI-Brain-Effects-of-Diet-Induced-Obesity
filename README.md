# Characterization of the Brain Effects of Diet-Induced Obesity in Mice Using PET-MRI Imaging

## Overview

This repository contains the source code developed for the analysis of preclinical PET-MRI data in the study *Characterization of the Brain Effects of Diet-Induced Obesity in Mice Using PET-MRI Imaging*.

The project investigates the effects of diet-induced obesity on cerebral glucose metabolism in mice using **18F-FDG PET-MRI imaging**. The study compares two dietary conditions, High Fat – High Sugar (HFHS) and Low Fat – Low Sugar (LFLS), considering sex-dependent differences across three brain regions: the hippocampus, hypothalamus and thalamus.

The repository includes the research abstract and the code developed for image data processing, quantitative analysis, kinetic modelling and statistical evaluation.

## Repository Contents

- **Abstract:** A summary of the research objectives, methodology and main findings.
- **Source code:** Scripts developed for PET-MRI data processing, quantitative analysis, statistical modelling and visualization.

## Methodology

The code implements two complementary approaches to PET data analysis:

### Static PET analysis

- Extraction of radiotracer activity from the selected regions of interest (ROIs).
- Calculation of Standardized Uptake Values (SUV), particularly SUVmean.
- Comparison between dietary groups, sexes and brain regions.
- Linear modelling and statistical analysis.
- Model selection using the Akaike Information Criterion (AIC).

### Dynamic PET analysis

- Extraction and processing of Plasma Time-Activity Curves (PTAC) and Tissue Time-Activity Curves (TTAC).
- Application of the Patlak graphical method.
- Estimation of the net FDG uptake rate (Ki).
- Calculation of the cerebral metabolic rate of glucose (CMRGlc).
- Statistical comparison of kinetic parameters.

## Regions of Interest

Four regions of interest were considered:

| ROI | Description |
|---|---|
| Hpp | Hippocampus |
| Hyp | Hypothalamus |
| Thl | Thalamus |
| Carotid | Carotid arteries (input function) |

## Software and Tools

The project uses the following software:

- **R:** Data processing, statistical analysis, kinetic modelling and visualization.
- **3D Slicer:** PET-MRI image processing, ROI segmentation and activity extraction.
- **MR Solutions Preclinical Scan:** PET image reconstruction.

## Data Availability

The experimental data used in this research are not included in this repository due to confidentiality restrictions.

Consequently, the source code is provided without the original experimental datasets. Running the complete analysis requires access to the corresponding PET-MRI data and associated experimental measurements.

## Author

**Salvador A. Rivas Sastre**

Universidad Autónoma de Madrid (UAM)

Instituto de Investigaciones Biomédicas Sols-Morreale (IIB)

## Acknowledgements

This work was developed at the Instituto de Investigaciones Biomédicas Sols-Morreale, in collaboration with the Universidad Autónoma de Madrid.

## License

See the [LICENSE](LICENSE) file for information regarding the use, distribution and modification of this repository.
