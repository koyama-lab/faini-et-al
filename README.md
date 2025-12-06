# Example data and code associated with the CLOK paper

This repository contains example data and code associated with [the CLOK paper](https://www.researchsquare.com/article/rs-7039578/v1). Other resources related to the paper are also available from the Del Bene lab ([https://github.com/del-bene-lab/Halotag-CLOK](https://github.com/del-bene-lab/CLOK_Faini-et-al)). 

 The local content includes:
- A demonstration Jupyter notebook showing how to run the analysis on example datasets.
- Example multicolor fluorescence images of HaloTag-labeled samples (NIfTI .nii.gz and .tif files), along with the corresponding regions of interest (ROIs).

In particular, the Jupyter notebook provides a complete walkthrough of the volumetric analysis pipeline used in the CLOK study to normalize, register, and perform age-group categorization. It covers:
- Loading .nii image volumes using nibabel
- Basic preprocessing and visualization
- Registering example images to a reference volume using [the greedy registration tool](https://github.com/pyushkevich/greedy)
- Applying transforms and inspecting alignment
- Determining the age group of interest based on the ratio of the first and the second dyes (ROI-based approach)
  
The notebook is intended both as a reproducible example accompanying the paper and as a template for applying the workflow to new datasets.

