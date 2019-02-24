Author: Robert Jirsaraie | Date: 01/18/2019 | Replicator: Antonia Kaczkurkin

# Replication of Sample Selection

### Timepont 1 Sample
All baseline data was pulled from the PNC datafreeze using the [DataBaseline.R](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/Sample/DataBaseline.R) script. This script found the 144 subjects of interest (these are the first 144 subjects who completed the GRMPY study), recoded variables for consistency, and created separate spreadsheets of their baseline psychometric data. Of the 144 subjects, 3 were excluded from the analyses due to image quality and 1 from missing clinical data to create a final TP1 sample of 140 subjects.
`/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/processedData/baseline/n140_Demo+Psych+DX+QA_20180531.rds`

### Timepoint 2 Sample
This project consisted of the first 144 participants that were recruited into the follow-up study (GRMPY). The [DataFollowUp.R](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/Sample/DataFollowUp.R) script pulled all data from Psycha1, created summary scores, and combined the demographic, clinical, and quality control data into a single spreadsheet. 3 subjects were excluded from analyses due to image quality resulting in a final TP2 sample of 141 subjects.
`/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/processedData/follow-up/n141_Demo+Psych+DX+QA_20180724.rds`


### Longitudinal Sample
The longitudinal sample consisted of 281 observations after applying exclusions from both timepoints. The resulting final sample consisted of 137 participants that had usable data between both timepoints. The [DataLongitudinal.R](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/Sample/DataLongitudinal.R) script combined the psychometric data from both timepoints, calculated new variables about the changes betweeen timepoints, and outputs the final spreadsheet.
`/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/processedData/longitudinal/n137_Demo+Psych+DX+QA_20180531.rds`

### Statistical Harmonization of Neuroimaging Data
All T1-weighted images were processed through the XCP Pipeline [Version 5](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/AntsCT/struct_pipeline_20180222.dsn) using the AntsCT software. After completion of the Non-Negative Matrix Factorization the output values were further processed through the [ComBat Algorithm](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/ComBat/NMFrunHarmonization.R) to remove variance introduced by different scanners between both timepoints. Harmonization was computed while controling for age, sex, and irritability.

TP1: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/processedData/baseline/n140_Nmf24BasesCT_COMBAT_TP1.csv`

TP2: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/processedData/follow-up/n141_Nmf24BasesCT_COMBAT_TP2.csv`

### Calculation of the Annualized Percent Changes within NMF Networks

The ComBat-corrected NMF values of all 24 networks were entered into the [CalcRateCT.R](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/Sample/CalcRateCT.R) script to calculate the rate of change between both timepoints
`/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/processedData/longitudinal/n137_Nmf24BasesCT_COMBAT_Rate.csv`
# Non-Negative Matrix Factorization Loadings

### Preprocessing on CfN

The NMF networks were created using 281 cortical thickness (CT) maps that were normalized to the custom PNC template with 2 mm voxels. The [SmoothCTmaps.sh](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CfN_Preprocessing/SmoothCTmaps.sh) script created a subject list, made copies of the raw CT maps, and applied a smoothing transform to increase the voxel size to 4 mm for better resolution.

Subject List: `/data/jux/BBL/studies/grmpy/processedData/NMF/ctRaw/n281_Cohort_2018.csv`                
Smooth CT Maps: `/data/jux/BBL/studies/grmpy/processedData/NMF/ctSmooth/*_CorticalThicknessNormalizedToTemplate_2mm_smoothed4mm.nii.gz`        


The [MasksCTmaps.sh](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CfN_Preprocessing/MasksCTmaps.sh) script made additional copies of the 281 raw CT maps to create subject-level masks by binarzing and thresholding (0.100) each image. Each subject-level mask was then combined to compute a group-level mask.

Group-level Mask: `/data/jux/BBL/studies/grmpy/processedData/NMF/ctMasks/n281_ctMask_thr9_2mm.nii.gz`

The [SplitHalfSample.rmd](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF_Loadings/CfN_Preprocessing/SplitHalfSample.rmd) script split the sample in half while controlling for age, sex, race, quality control ratings, and irritability. This produced two subject files that were used for the cross-validation of NMF loadings.

Train Subject List: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/NMF_Loadings/n140_T1_test_bblids_scanids.csv`     
Test Subject List: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/NMF_Loadings/n141_T1_train_bblids_scanids.csv`

The smooth CT maps, group-level CT mask, and the three subject lists were transferred to CBICA using the [CfNtransferCBICA.sh](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CfN_Preprocessing/CfNtransferCBICA.sh) script. 

### NMF Processing on CBICA
Four fixed scripts need to be on CBICA prior to executing NMF analyses: 1) [submit_script_extractBasesMT.sh](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CBICA_NMFprocessing/submit_script_extractBasesMT.sh) reformatted NMF jobs for submissions, 2) [extractBasesMT](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CBICA_NMFprocessing/extractBasesMT) ran the NMF analyses, 3) [Hungarian.m](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CBICA_NMFprocessing/Hungarian.m) contained important split-half reproducibility functions, and 4) [clustering_adjustedRand_fast.m](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CBICA_NMFprocessing/clustering_adjustedRand_fast.m) evaluated split-half reproducibility.

CBICA Scripts: `/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/scripts/`

NMF was run on the full sample using the [Run_Full_NMF_CT.sh](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CBICA_NMFprocessing/Run_Full_NMF_CT.sh) script. The [calcRecError_CT.m](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CBICA_NMFprocessing/calcRecError_CT.m) matlab script evaluated the ideal number of NMF loadings using a reconstruction error gradient -- the following matlab command was run before calling script: `addpath('/sbia/sbiasfw/external/matlab/extras/nifti/20130306/')`.

Full-Sample Output: `/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/n281_Full/NumBases*/OPNMF/ResultsExtractBases.mat`       
Reconstruction Error Gradient: `/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/graphs/full/reconstructionErrorGradient_CT.png`

NMF was run on the split-half sample using the [Run_SplitHalf_NMF_CT.sh](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CBICA_NMFprocessing/Run_SplitHalf_NMF_CT.sh) script and the [evaluateReproducibility.m](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CBICA_NMFprocessing/evaluateReproducibility.m) script evaluated the reproducibility of the two samples, as measured by the Adjusted Rand Index. The 24-network resolution was selected on this basis of split-half reproducibility. The following path was added in matlab: `addpath('/sbia/sbiasfw/external/matlab/extras/nifti/20130306/')` before calling the script: `evaluateReproducibility('/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/n141_train','/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/n140_test')`. 

Split-Half Output: `/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/n1*_t*/NumBases*/OPNMF/ResultsExtractBases.mat`               
Adjusted Rand Index: `/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/graphs/splithalf/AdjustedRandIndex_CT.pdf`

A final spreadsheet of the 24 network solution was generated using the [formatNmfData_CT.m](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CBICA_NMFprocessing/formatNmfData_CT.m) script to merge the subject-level data and the [Add_bblids.R](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/NMF/CBICA_NMFprocessing/Add_bblids.R) script to match the each observation with its associated scanid.

Final Spreadsheet: `/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/dataset/n281_Nmf24Bases_CT_bblids.csv`

# Timepoint 2 Cross-sectional Analyses

All Cross-sectional analyses were analyzed with generalized additive models. The NMF networks were always the response variable, while the predictors included a penalized spline of age (k=4), irritability (log(ARI+1)), sex, and the quality rating of the T1-weighted image. The [Analyze_ARI_Baseline.R](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/Analysis_TP1/Analyze_ARI_Baseline.R) script was used to analyze the main effects from the baseline CT networks, and additional scripts that executed the sensitivity and moderation analyses can be found in the [Analysis_TP1](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/Analysis_TP1) directory. 

TP1 Cross-sectional Findings: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/output/FINAL/baseline/n140_rds_n140_Demo+Psych+DX+QA_20180531_inclusion_t1Exclude_ROI_n140_Nmf24BasesCT_COMBAT_TP1/gam_formula_sageAtScan1k4_sex_averageManualRating_ari_log_FOLLOWUP_coefficients.csv`

Similarity, main effects at follow-up were analyzed using the [Analyze_ARI_Followup.R](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/Analysis_TP2/Analyze_ARI_Followup.R) script, and additional scripts that ran the sensitivity and moderation analyses can be found in the [Analysis_TP2](https://github.com/PennBBL/jirsaraieStructuralIrritability/tree/master/Analysis_TP2) directory.

TP2 Cross-sectional Findings: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/output/FINAL/follow-up/n141_rds_n141_Demo+Psych+DX+QA_20180724_inclusion_t1Exclude_ROI_n141_Nmf24BasesCT_COMBAT_TP2/gam_formula_sScanAgeYearsk4_sex_rating_ari_log_coefficients.csv`

# Longitudinal Analyses on Annual Percent Changes

Similar to the cross-sectional analyses, the annual percent changes in NMF networks were always the response variables and the predictors included a penalized spline of baseline age (k=4), sex, irritability (log(ARI+1)), and the average quality rating of both T1-weighted images for each subject. The [Analyze_ARI_Rate.R](https://github.com/PennBBL/jirsaraieStructuralIrritability/blob/master/Analysis_Rate/Analyze_ARI_Rate.R) script analyzed the main effects from the longitudinal analyses, and additional scripts were used to compute the sensitivity and moderation analyses which can be found in the [Analysis_Rate](https://github.com/PennBBL/jirsaraieStructuralIrritability/tree/master/Analysis_Rate) directory.

Longitudinal Findings: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/output/FINAL/longitudinal/n137_rds_n137_Demo+Psych+DX+QA_20180531_inclusion_DeltaT1Exclude_ROI_n137_Nmf24BasesCT_COMBAT_Rate/gam_formula_sTP1_ageAtScan1k4_TP2_sex_DeltaQA_TP2_ari_log_coefficients.csv`

