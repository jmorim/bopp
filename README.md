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
`runCampaign` outputs a serialized json file representing the campaign, 
and a plot showing optimization progress over evaluations.

![Example progress plot](example_plot.png "Example progress plot")

Campaign data can be loaded with `loadCampaign` from the json file. The optimal
parameters are the recommendations yielding the maximum peak picking score (PPS).
``` pos_campaign <- loadCampaign(
'campaigns/seeds_for_paper/pp_campaign_results_POS_seed17_20261107_1559.json' )

best_params <- pos_campaign$measurements |>
  dplyr::slice_max(PPS, n = 1)

cwp <- CentWaveParam(
  ppm = best_params$ppm.find,
  peakwidth = c(best_params$min_peakwidth, best_params$max_peakwidth),
  noise = 10^best_params$log_noise,
  prefilter = c(best_params$prefilter_scans, 10^best_params$log_prefilter_intensity),
  snthresh = 0,
  mzdiff = 0.001
)
```