OPEsFinder 1.3.1
=================

Overview
--------
OPEsFinder is a Windows desktop tool for organophosphate ester (OPE) screening.
It implements the following workflow:

1. MS1 candidate screening
   Generates candidate molecular formulas from m/z, mass tolerance, element
   limits, RDBE, and organophosphate structural rules.

2. OPE / No-OPE identification
   Uses 0.5 Da dual-channel mass-spectral binning and a five-fold MLP ensemble.

3. Use-class prediction
   For spectra predicted as OPE, uses 45 graph-based features and XGBoost to
   predict one of four use classes.

Class mapping:
  0 = FRP  Flame retardants and plasticizers
  1 = PP   Pesticides and pharmaceuticals
  2 = ISI  Industrial synthetic intermediates
  3 = LMI  Life metabolic intermediates

This version does not include SHAP explanations, model retraining, Optuna
optimization, ablation experiments, or external-validation plotting.

Input Formats
-------------
MS/MS input (required; either format):

1. MSP file
   Recommended fields for each record:
   Name:
   DB#:
   PrecursorMZ:
   Ion_mode: POSITIVE
   Collision_energy:
   Precursor_type: [M+H]+
   Num Peaks:
   m/z intensity
   ...

2. CSV / TSV / XLSX long table
   Required columns:
   SampleID, PrecursorMZ, Ion_mode, Collision_energy, mz, intensity
   SampleID may be replaced by DB# or Name.
   A single-spectrum table without SampleID is also supported.

MS1 input (optional):
   CSV / TSV / XLSX with Mass and Intensity columns.

Version
-------
Application version: 1.3.1
Model version: 2026.12-v1
