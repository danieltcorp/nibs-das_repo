# NIBS-DAS Motor Evoked Potential Example Dataset (Collated)


## Overview

- **Project name**: NIBS-DAS Motor Evoked Potential Example Dataset (Collated)
- **Project years**: 2025 - 2026
- **Brief overview**:  
  This dataset represents an example study of transcranial magnetic stimulation (TMS) applied to the left motor cortex in healthy subjects, measuring motor evoked potentials with single and paired-pulses, measuring short-interval intracortical inhibition (SICI). The purpose is to provide a dataset to demonstrate the NIBS-DAS pipeline.  
 
- **Description of folder contents**:  
  - `code` folder contains data management (dm) and data analysis (da) code files written for R (R Core Team, 2021) and Stata (StataCorp, 2023).  
  - `old` folder is empty, but can be used for version control by saving past versions of collated dataset.
  - `outputfiles` folder contains saved statistical outputs. View these files for examples of the analyses demonstrated in the data analysis (da) code file. 
  - `usedata` folder contains '_copy' versions of collated datasets. These _copy files exist to separate the original collated dataset from the working dataset, and safeguard against accidental modification or overwriting of the original dataset. After running the 'data management' (dm) code file, new files will be created and saved within this folder showing the results of transformation operations for 'uncollapsed', 'blockmean, and 'blockmean_long' data layout.
  - `nibs-das_mep_exampledata_2026-12-14` file contains fictional dataset demonstrating an example collated motor evoked potential dataset layout.

- **Independent variables**:  
  - MEPType (conditioned vs. unconditioned MEPs)  
  - muscle (FDI vs APB)  
- **Dependent variables**:  
  - mep_ampl (MEP amplitudes) 
- **Control variables**:  
  - Age
  - Sex
- **Quality assessment**:  

---

## Methods

### Subjects
- **Recruitment**: n/a  
- **Inclusion criteria**: Standard inclusions 
- **Exclusion criteria**: Standard TMS safety exclusions

### Apparatus
- TMS delivered with Magstim 200 BiStim2 stimulator using a figure-8 coil.  
- Coil positioned over left M1  
- Test (single) TMS pulses applied at 120% RMT and conditioning pulses applied at 80% RMT
- MEPs measured from FDI and APB muscles using surface EMG.  

### Initial setup
- RMT determined from motor cortex stimulation.    

### Study organization
- SICI experiment   

### Study details
 
### Additional data acquired

### Experimental location
- n/a

### Missing data
- n/a

### Notes
- Dataset is for demonstration only  
- Intended to illustrate NIBS-DAS
- Examples of complete metadata for this project are provided at https://github.com/danieltcorp/nibs-das_repo/tree/main/raw_data_examples/mep_example