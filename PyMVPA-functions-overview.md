Here we briefly outline the function available in PyMVPAw. These functions all serve the general purpose of multi-variate pattern analyses of functional neuroimaging data (e.g., machine-learning classification analyses, representational similarity analyses).

## Organization
The functions may be generally organized into several categories:
1. Data management tools (data transformation, exploration, wrangling, etc.)
2. Analyses (local region-of-interest and whole-brain searchlight):
* Classification analyses (e.g., support vector machine, between-condition classification)
* Pattern similarity analyses (e.g., representational similarity analyses, trial-by-trial similarity analyses)
3. Significance testing (e.g., permutation testing, non-parametric cluster thresholding)

### Data management tools
- load_subj_data(): load subject datasets and attributes (via nifti and sample attribute files, e.g., targets)
- omit_targets(),select_targets(): slice datasets to focus on specific target conditions


Statistical analyses
- Region-of-interest (ROI) analyses
- Searchlight (whole-brain) analyses
3. Multiple-comparisons corrections


