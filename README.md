# Characterization of the Brain Effects of Diet-Induced Obesity in Mice Using PET-MRI Imaging

## Overview

This repository contains the code developed for the analysis of preclinical PET-MRI data in a study investigating the effects of diet-induced obesity on cerebral glucose metabolism in mice.

The study evaluates the metabolic effects of two different dietary conditions:

- **HFHS (High Fat – High Sugar):** High-fat diet (45 kcal% fat, 30 kcal% sucrose).
- **LFLS (Low Fat – Low Sugar):** Low-fat diet (10 kcal% fat).

The experimental study includes PET-MRI acquisitions of mice, separated by sex and dietary group, using **18F-FDG (Fluorodeoxyglucose)** as a radiotracer to investigate cerebral glucose uptake.

The main objective is to characterize differences in glucose metabolism between dietary groups and investigate possible sex-dependent effects in three brain regions: the hippocampus, hypothalamus and thalamus.

## Methodology

The analysis is divided into two main approaches: static and dynamic PET analysis.

### 1. Static PET analysis

Static analysis is performed using the last frame of the dynamic PET acquisition, allowing the tracer distribution to approach a stationary physiological state.

The main parameter calculated is the **Standardized Uptake Value (SUV)**, particularly SUVmean, which represents the normalized radiotracer concentration in the region of interest.

The analysis includes:

- Extraction of radiotracer activity from the selected regions of interest (ROIs).
- Calculation of SUVmean.
- Comparison between dietary groups and sexes.
- Statistical analysis of the effects of diet, sex, body weight and blood glucose concentration.
- Construction of linear models and model selection using the Akaike Information Criterion (AIC).

### 2. Dynamic PET analysis

Dynamic analysis is performed using the temporal evolution of radiotracer activity throughout the acquisition.

The acquisition consists of 24 frames with the following temporal distribution:

| Number of frames | Duration (s) |
|---|---:|
| 10 | 30 |
| 5 | 60 |
| 5 | 120 |
| 2 | 300 |
| 2 | 600 |

Two types of time-activity curves are obtained:

- **PTAC (Plasma Time-Activity Curve):** Derived from the carotid arteries and used as an image-derived input function.
- **TTAC (Tissue Time-Activity Curve):** Derived from the brain regions of interest.

These curves are used to perform kinetic analysis through the **Patlak graphical method**.

The main parameters obtained are:

- **Ki:** Net FDG uptake rate.
- **V₀:** Intercept of the Patlak linear regression.
- **CMRGlc:** Cerebral metabolic rate of glucose.

The cerebral metabolic rate of glucose is calculated as:

\[
CMR_{Glc} = \frac{K_i \cdot Glc}{LC}
\]

where \(Glc\) represents blood glucose concentration and \(LC\) is the lumped constant, set to 0.6.

## Regions of Interest (ROIs)

Four regions of interest are considered during image processing:

| ROI | Description |
|---|---|
| Hpp | Hippocampus |
| Hyp | Hypothalamus |
| Thl | Thalamus |
| Carotid | Carotid arteries (input function) |

The carotid arteries are used to obtain the plasma input function, while the three brain regions are used for tissue kinetic analysis.

## Software and Tools

The study uses the following software:

- **R:** Statistical analysis, data processing, kinetic modelling and visualization.
- **3D Slicer:** PET-MRI image processing, ROI segmentation and activity extraction.
- **MR Solutions Preclinical Scan:** PET image reconstruction.

The PET images are reconstructed using the Ordered Subset Expectation Maximization (OSEM) algorithm.

The reconstruction protocol selected for the study uses:

- 6 iterations.
- 32 subsets.
- 0.28 mm voxel size.

The reconstructed images are corrected for decay, attenuation, scatter, dead time, random coincidences and detector normalization.

## Statistical Analysis

Statistical analysis is performed in R.

The main analyses include:

- Descriptive statistics.
- Comparison of SUVmean between dietary groups, sexes and brain regions.
- Linear regression models.
- Model selection using AIC.
- Analysis of variance (ANOVA).
- Student's t-tests.
- Patlak linear regression and comparison of kinetic parameters.

The objective is to identify statistically significant differences in cerebral glucose uptake and investigate possible metabolic differences associated with diet and sex.

## Main Findings

The main findings of the study are:

- SUVmean shows statistically significant differences between dietary groups, with higher values in HFHS mice across all investigated brain regions.
- No statistically significant differences in SUVmean are found between sexes or brain regions.
- Dynamic PET analysis using the Patlak method does not reveal statistically significant differences in Ki or CMRGlc between dietary groups, sexes or brain regions.
- HFHS males show a tendency towards higher Ki and CMRGlc values, although these differences do not reach statistical significance.

These findings suggest that static PET measurements are sensitive to diet-associated changes in cerebral FDG uptake, while dynamic kinetic parameters require further investigation.

## Limitations

The main limitations of the study are related to the number of animals available for dynamic analysis and the quality of some PET acquisitions.

Several animals could not be included in the dynamic analysis because of poor image quality, reducing the statistical power of the kinetic comparisons.

Further studies with larger cohorts, improved acquisition protocols and more comprehensive kinetic modelling are necessary to clarify the metabolic effects of diet-induced obesity.

## References

The scientific background and methodology of this work are based on the references included in the original research manuscript, particularly studies concerning:

- Neuroinflammation and diet-induced obesity.
- Cerebral glucose metabolism.
- PET-MRI imaging and quantitative PET analysis.
- FDG kinetic modelling and the Patlak method.

## Author

**Salvador A. Rivas Sastre**

Universidad Autónoma de Madrid (UAM)

Instituto de Investigaciones Biomédicas Sols-Morreale (IIB)

## Acknowledgements

This work was developed in the context of a research project involving the Biomedical and Biophysical MR group at the Instituto de Investigaciones Biomédicas Sols-Morreale.

## License

See the [LICENSE](LICENSE) file for information regarding the use, distribution and modification of this repository.
