Cox Feature Importance Pipelines
================================

Three Cox-based feature-selection strategies are implemented, each in its
own subfolder. Each strategy is run twice: once on ParkWest (primary) and
once on PPMI (external validation), giving six pipeline configurations
total. Common functionality (data loaders, feature maps, screening,
models, diagnostics) lives under Common/.


Pipeline overview
-----------------
  Strategy           ParkWest folder     PPMI folder            Output folder
  ---------------    ----------------    -------------------    --------------
  Literature         Litterature/        Litterature_PPMI/      Results/Cox/Litterature_PW/
                                                                Results/Cox/Litterature_PPMI/
  Top-8 univariate   Univariate/         Univariate_PPMI/       Results/Cox/Top8_PW/
                                                                Results/Cox/Univariate_PPMI/
  Domain-stratified  Domain/             Domain_PPMI/           Results/Cox/Domain_PW/
                                                                Results/Cox/Domain_PPMI/

  Literature  : 30 curated features from published PD fall-risk studies;
                screened, deduplicated, then fit jointly in one Cox model.
  Top-8       : auto-discover all dynamic features, screen univariately,
                pick the top 8 (significant, non-redundant) by p-value.
  Domain      : screen each clinical domain separately, fit per-domain
                multivariable models, pick one representative per domain,
                fit a final cross-domain Cox model.

  ParkWest pipelines  run end-to-end (screen + fit + diagnostics).
  PPMI literature/top-8 pipelines use Variant A: the ParkWest-selected
                        feature set is translated to PPMI columns through
                        the cross-cohort feature map (no re-screening on
                        PPMI). The PPMI domain pipeline IS re-run end-to-end.


Common modules (Programs/Cox/Common/)
-------------------------------------
  domain_feature_lists.py       ParkWest per-domain feature lists
  ppmi_feature_map.py           PPMI per-domain feature lists + inversion rules
  cross_cohort_mapping.py       ParkWest -> PPMI column mapping
  ppmi_data_loader.py           load PPMI raw CSVs into a clean long-format DF
  univariate_cox_model_screening.py
                                ParkWest data loader, V9 guard, 58% filter,
                                LOCF, dynamic-feature discovery, univariate
                                Cox screening
  multivariable_cox_feature_importance.py
                                VIF screening, standardisation, Cox fitting,
                                results tables, forest plots, performance
  cox_diagnostics.py            Schoenfeld residual test + plot
  plot_km_per_pipeline.py       Kaplan-Meier curves stratified by risk
                                quartile of the Cox linear predictor


How to run
----------
All scripts use absolute paths via pathlib.Path. You can run them from
any working directory. Examples below assume Alan_Sondre/ is the cwd.

  Literature (ParkWest):
      python Programs/Cox/Litterature/run_pipeline.py
      python Programs/Cox/Litterature/build_literature_feature_sets.py
          (optional: derive 20/15/10-feature subsets for the LSTM literature
           baseline; not required for the Cox model itself)

  Top-8 (ParkWest):
      python Programs/Cox/Univariate/run_pipeline.py

  Domain (ParkWest) -- three stages, run in order:
      python Programs/Cox/Domain/run_domain_univariate.py
      python Programs/Cox/Domain/run_domain_multivariable.py
      python Programs/Cox/Domain/run_final_combined_model.py
      python Programs/Cox/Domain/plot_domain_importance.py

  Literature (PPMI validation):
      python Programs/Cox/Litterature_PPMI/run_pipeline.py
          (requires ParkWest literature results to exist first)

  Top-8 (PPMI validation):
      python Programs/Cox/Univariate_PPMI/run_pipeline.py
          (requires ParkWest top-8 results to exist first)

  Domain (PPMI end-to-end) -- three stages, run in order:
      python Programs/Cox/Domain_PPMI/run_ppmi_univariate.py
      python Programs/Cox/Domain_PPMI/run_ppmi_multivariable.py
      python Programs/Cox/Domain_PPMI/run_ppmi_final_model.py
      python Programs/Cox/Domain_PPMI/plot_domain_importance.py

Recommended order if running everything from scratch:

  1. ParkWest Literature     (Litterature/run_pipeline.py)
  2. ParkWest Top-8          (Univariate/run_pipeline.py)
  3. ParkWest Domain         (3 scripts in Domain/, in order, then the plot)
  4. PPMI Literature         (Litterature_PPMI/run_pipeline.py)
  5. PPMI Top-8              (Univariate_PPMI/run_pipeline.py)
  6. PPMI Domain             (3 scripts in Domain_PPMI/, in order, then the plot)


Inputs
------
  ParkWest: Data/ParkWest/Raw/ParkVest_ClinicalData_with_Metadata.xlsx
            (wide-format Excel with one row per patient and visit-numbered
             columns V{1..21}_DateVisit / V{1..21}_<feature>)

  PPMI    : Data/PPMI/Raw/<LONI exports>.csv
            (downloaded from https://www.ppmi-info.org; see the top-level
             ReadME.txt for the list of expected files)

The data quality filters applied during screening are:
  V9 guard        : exclude features whose first measurement appears after V9
  58% threshold   : require a patient to have data at >= 58% of attended
                    visits for the feature to be retained for that patient
  Median fill     : leading NaNs are filled with the cross-sectional median
  LOCF            : last observation carried forward for mid-sequence gaps


Outputs
-------
All Cox outputs land under Results/Cox/<pipeline>/. Each pipeline writes:

  univariate_results.csv             per-feature univariate Cox results
  feature_selection_report.txt       human-readable selection trace
  vif_table.csv                      VIF before / after refinement
  correlation_matrix.csv             retained-feature correlations
  correlation_heatmap.png            ditto, as figure
  multivariable_cox_results.csv      hazard ratios + 95% CI + p for the
                                     final multivariable model
  multivariable_forest_plot.png      forest plot of HRs
  multivariable_model_performance.txt
                                     C-index, AIC, log-likelihood, EPV
  schoenfeld_test.csv                Schoenfeld residual test (PH assumption)
  schoenfeld_residuals_plot.png      ditto, as figure

Domain pipelines additionally write:
  <domain>/                          per-domain folder with the same files
                                     as above for the within-domain fit
  domain_screening_summary.csv       summary across all domains (screening)
  domain_multivariable_summary.csv   summary across all domains (multivariable)
  domain_cindex_<cohort>.png         per-domain C-index bar chart
  final_combined_model/              cross-domain combined model (multi-stage)

Risk-stratified Kaplan-Meier curves (log-rank test across quartiles of
the Cox linear predictor) are written by plot_km_per_pipeline.py to
Results/Cox/<pipeline>/km_survival_by_risk_quartile_<pipeline>.png.

All writes use mode 'w' (overwrite). Re-running a pipeline replaces its
output, never appends.


Adapting the pipelines to a new dataset
---------------------------------------
The simplest path is to mirror the existing PPMI integration:

  1. Add a data loader under Common/ that returns a wide-format DataFrame
     with one row per patient containing the visit dates, the event-defining
     columns, and the candidate features. See Common/ppmi_data_loader.py
     for the expected interface (load_<cohort>(), build_<cohort>_long_format()).

  2. Define per-domain feature lists for the new cohort in a new
     Common/<cohort>_feature_map.py, mirroring ppmi_feature_map.py.
     Include an apply_feature_inversions() function that flips features
     where higher = better (e.g. Schwab-England) so the directionality
     of the hazard ratios is comparable across features.

  3. Add a cross-cohort mapping file under Common/ that translates from
     the canonical column names used by the literature/top-8 pipelines
     to the new dataset's column names.

  4. Duplicate one of the existing pipeline folders (e.g.
     Litterature_PPMI/) and update the imports and OUTPUT_DIR. The
     Variant A logic and shared model functions stay the same.

The fall-event definition is currently hard-coded per cohort inside
each data loader. If you change the event definition, change it there
and re-run all pipelines from scratch.


Dependencies
------------
  pandas, numpy, scipy, scikit-learn
  lifelines              Cox time-varying models, Kaplan-Meier
  statsmodels            VIF computation
  matplotlib, seaborn    figures
  openpyxl               read ParkWest .xlsx

See the top-level ReadME.txt for environment setup.


Notes and gotchas
-----------------
- The Cox models are time-varying (counting-process format). Each patient
  contributes multiple (start, stop, event) intervals, one per visit
  interval. The screening filters above are applied BEFORE conversion to
  long format.

- Hazard ratios are reported per one-standard-deviation increase of the
  standardised feature, not per raw unit. The standardisation is fit on
  the analytic long-format data.

- Some features violate the proportional-hazards assumption (notably PIGD
  in the ParkWest domain and top-8 pipelines). Hazard ratios for these
  features should be read as time-averaged effects across follow-up
  rather than constant instantaneous effects. The Schoenfeld test results
  are written to schoenfeld_test.csv for each pipeline.

- The PPMI domain pipeline's final combined model fits on a small
  complete-case sample (~41 patients, ~30 events) because it joints six
  different MDS-UPDRS scales / questionnaires. Treat its hazard ratios
  as directional only; the primary PPMI cross-cohort message rests on
  the literature and top-8 replications, which retain adequate EPV.
