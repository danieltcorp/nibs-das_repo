# NIBS-DAS Clinical rTMS Example Dataset (Collated)


## Overview

- **Project name**: NIBS-DAS Clinical rTMS Example Dataset (Collated)
- **Project years**: 2025 - 2026
- **Brief overview**:  
  This dataset represents an example clinical trial of high-frequency repetitive transcranial magnetic stimulation (rTMS) applied to the left dorsolateral prefrontal cortex (DLPFC) for patients with major depressive disorder (MDD). The purpose is to provide a collated dataset to demonstrate the NIBS-DAS pipeline.
   
- **Description of folder contents**:  
  - `code` folder contains data management (dm) and data analysis (da) code files written for R (R Core Team, 2021) and Stata (StataCorp, 2023).  
  - `old` folder is empty, but can be used for version control by saving past versions of collated data.
  - `outputfiles` folder contains saved statistical outputs. View these files for examples of the analyses demonstrated in the data analysis (da) code file.   
  - `usedata` folder contains '_copy' versions of collated datasets. These _copy files exist to separate the original collated dataset from the working dataset, and safeguard against accidental modification or overwriting of the original dataset. After running the 'data management' (dm) code file, new files will be created and saved within this folder showing the results of transformation operations for 'long', 'wide' and 'collapsed' data layout.
  - `nibs-das_clinical_exampledata_2026-12-14` file contains fictional dataset demonstrating a example clinical dataset layout.
  - `nibs-das_clinical_seconddataset_2026-12-14` file contains second fictional collated clinical dataset. Used to demonstrate data management operations for combining multiple datasets together.
 
- **Independent variables**:  
  - group (real vs sham rTMS)  
  - session (ses-pre vs ses-post1)  
- **Dependent variables**:  
  - madrs scores  
- **Control variables**:  
  - Age
  - Sex
- **Quality assessment**:  

---

## Methods

### Subjects
- **Recruitment**: n/a  
- **Inclusion criteria**: Diagnosis of major depressive disorder (MDD).  
- **Exclusion criteria**: Standard TMS safety exclusions

### Apparatus
- rTMS delivered using a MagVenture MagPro R30 stimulator using a figure-8 coil.  
- Coil positioned over left DLPFC  

### Initial setup
- RMT determined from motor cortex stimulation.    

### Study organization
- rTMS intervention  
- Pre- and Post-intervention clinical assessments (madrs).  

### Study details
- rTMS applied at 10 Hz, 120% RMT, left DLPFC.  
- Sham condition applied at same parameters with sham coil. 

### Additional data acquired
- Clinical scales: madrs.
- Additional diagnoses
- Medications
- Years of education
- Patient demographics 

### Experimental location
- n/a

### Missing data
- n/a

### Notes
- Dataset is for demonstration only
- Intended to illustrate NIBS-DAS
- Examples of complete metadata for this project are provided at https://github.com/danieltcorp/nibs-das_repo/tree/main/raw_data_examples/clinical_example