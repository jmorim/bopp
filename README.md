# _bopp_, Bayesian optimized peak picking for _xcms_

## Installation
```
pak::pak('jmorim/bopp')
```

## Use
```
library(bopp)

# Load mzML data, e.g. QCs, filtering by RT as needed
pos_data <- Sys.glob('_mzML/POS*QC*.mzML') |>
  MsExperiment::readMsExperiment() |>
  xcms::filterRt(c(25, 480))
plan(multisession, workers = 8)
opt_campaign <- runCampaign(
  data = pos_data,
  lower = xcms::CentWaveParam(
    ppm = 1,
    peakwidth = c(2, 3),
    prefilter = c(2, 10^4),
    noise = 10^4
  ),
  upper = xcms::CentWaveParam(
    ppm = 20,
    peakwidth = c(6, 30),
    prefilter = c(12, 10^8),
    noise = 10^8
  ),
  beta_cor_threshold = 0.85,
  budget = 200L,
  batch_size = 4L,
  seed = 1L,
  switch_after = 1L,
  out_dir = 'campaigns',
  overwrite = FALSE
)
```