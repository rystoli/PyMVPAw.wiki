Here we briefly outline the function available in PyMVPAw. These functions all serve the general purpose of multi-variate pattern analyses of functional neuroimaging data (e.g., machine-learning classification analyses, representational similarity analyses).

---

## Organization
The functions may be generally organized into several categories:
1. Data management tools (data transformation, exploration, wrangling, etc.)
2. Analyses (local region-of-interest and whole-brain searchlight):
* Classification analyses (e.g., support vector machine, between-condition classification)
* Pattern similarity analyses (e.g., representational similarity analyses, trial-by-trial similarity analyses)
3. Significance testing (e.g., permutation testing, non-parametric cluster thresholding)

---

# Functions overview

## Data management tools
* load_subj_data(): load subject datasets and attributes (via nifti and sample attribute files, e.g., targets)
* omit_targets(),select_targets(): slice datasets to focus on specific target conditions
* mask_dset(): mask PyMVPA dataset with nifti mask
* plotteRy_Brain(): plot PyMVPA datasets
* ds2nifti(), datadict2nifti(): write PyMVPA datasets to NIfTI formation
* sa2csv(): save sample attributes per sample to output CSV file
* sxs2dset(): save CSV with sample as rows, with sample attributes, and, neural pattern similarity between that sample and the average neural pattern of another target conditions (e.g., how similar is this 'Male' face trial to the average pattern of 'Male'?)

## Analyses
Analysis functions are formatted in an easily accessible way to navigate. 
* Functions are organized by ROI (function prefix 'roi_') and searchlight (function prefix 'sl_') application (roi_wraps.py and searchlight_wraps.py)
* Most analysis algorithms may be applied to single subject datasets (function suffix '_1Ss') or an entire set of subjects simultaneously (function suffix '_nSs')

### Classification analyses
* roiClass_nSs(),slClass_nSs

Statistical analyses
- Region-of-interest (ROI) analyses
- Searchlight (whole-brain) analyses
3. Multiple-comparisons corrections


