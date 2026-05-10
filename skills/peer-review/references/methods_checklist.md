# Domain-Specific Methods Checklist

## General Methods Checks (All Disciplines)

- [ ] All equations defined with symbols and units consistent throughout
- [ ] Uncertainty/error analysis present for all key quantitative results
- [ ] All assumptions explicitly stated, including when they break down
- [ ] Computational workflow described: language version, key library versions, parameter choices
- [ ] Data collection protocols sufficient for independent replication
- [ ] Method choice justified; alternatives acknowledged
- [ ] Statistical tests appropriate for data type; assumptions met

## Seismic Data Processing

- [ ] Instrument response corrected? Method of correction stated?
- [ ] Processing steps fully specified: filtering (type, corner frequencies), windowing, decimation
- [ ] Data quality criteria stated (SNR threshold, minimum stations, azimuthal coverage)
- [ ] Instrument metadata source identified (IRIS, local network)
- [ ] Time corrections applied if needed
- [ ] Component rotation specified if applicable (Z-N-E to Z-R-T)

## Earthquake Catalogs

- [ ] Catalog source identified with version/access date
- [ ] Completeness magnitude (Mc) estimated and stated
- [ ] Detection method and picking algorithm specified
- [ ] Location method and velocity model identified
- [ ] Location uncertainties provided (horizontal, vertical, time)
- [ ] Magnitude type specified (ML, MW, mb, etc.)
- [ ] Declustering method stated if applied
- [ ] Catalog time span and geographic extent defined

## Waveform Modeling

- [ ] Green's function calculation method and code specified
- [ ] Velocity model described and justified (1D, 3D, source)
- [ ] Frequency range of modeling stated and justified
- [ ] Source parameterization described (point source, finite fault)
- [ ] Fit metrics defined (variance reduction, L2 misfit, cross-correlation)
- [ ] Sensitivity to velocity model tested

## Seismic Inversions

- [ ] Forward model described completely
- [ ] Regularization type and parameter justified
- [ ] Resolution characterized: checkerboard tests, resolution matrix, or spike tests
- [ ] Uncertainty quantified: covariance matrix, bootstrap, or Bayesian posterior
- [ ] Trade-offs between model parameters discussed
- [ ] Starting model sensitivity tested
- [ ] Convergence criteria stated

## Machine Learning Applications

- [ ] Train/validation/test split described
- [ ] Splits are spatially and/or temporally independent (no data leakage)
- [ ] Architecture fully specified (layers, activation functions, dimensions)
- [ ] Hyperparameters reported (learning rate, batch size, epochs, optimizer)
- [ ] Training details: convergence curves, early stopping criteria
- [ ] Baseline comparison to conventional method provided
- [ ] Uncertainty estimates for model outputs
- [ ] Generalization tested on independent dataset
- [ ] Feature importance or interpretability analysis included

## Statistical Analysis

- [ ] Null hypotheses stated explicitly
- [ ] Test assumptions verified (normality, independence, homoscedasticity)
- [ ] p-values interpreted correctly (not "significant" for p=0.049 and "not significant" for p=0.051)
- [ ] Multiple testing correction applied if >3 tests (Bonferroni, FDR)
- [ ] Effect sizes and confidence intervals reported alongside p-values
- [ ] Sample size justified (power analysis or rationale)
- [ ] Missing data handling described

## Numerical Modeling

- [ ] Governing equations stated
- [ ] Boundary and initial conditions specified
- [ ] Grid/mesh resolution justified with convergence tests
- [ ] Time stepping scheme and stability criteria described
- [ ] Model validation against analytical solutions or benchmarks
- [ ] Parameter sensitivity analysis performed
- [ ] Computational resources and runtime reported

## Geodetic Data

- [ ] Processing software and version specified
- [ ] Reference frame stated
- [ ] Corrections applied: tropospheric, ionospheric, tidal, loading
- [ ] Time series analysis: noise model, trend estimation method
- [ ] Outlier removal criteria stated
- [ ] Uncertainties on velocity/displacement estimates provided

## Field Observations

- [ ] Site selection criteria described
- [ ] Sampling strategy justified
- [ ] Instrument deployment details: spacing, orientation, coupling
- [ ] Environmental conditions documented
- [ ] Quality control procedures described
- [ ] GPS coordinates of measurement sites provided (or justification for withholding)
