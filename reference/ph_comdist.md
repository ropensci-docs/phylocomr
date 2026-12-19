# comdist

Outputs the phylogenetic distance between samples, based on phylogenetic
distances of taxa in one sample to the taxa in the other

## Usage

``` r
ph_comdist(
  sample,
  phylo,
  rand_test = FALSE,
  null_model = 0,
  randomizations = 999,
  abundance = TRUE
)

ph_comdistnt(
  sample,
  phylo,
  rand_test = FALSE,
  null_model = 0,
  randomizations = 999,
  abundance = TRUE
)
```

## Arguments

- sample:

  (data.frame/character) sample data.frame or path to a sample file

- phylo:

  (character/phylo) One of: phylogeny as a newick string (will be
  written to a temp file) - OR path to file with a newick string - OR a
  an ape `phylo` object. required.

- rand_test:

  (logical) do you want to use null models? Default: `FALSE`

- null_model:

  (integer) which null model to use. See Details.

- randomizations:

  (numeric) number of randomizations. Default: 999

- abundance:

  (logical) If `TRUE` (default) computed accounting for abundance.
  Otherwise, uses presence-absence.

## Value

data.frame or a list of data.frame's if use null models

## Details

See
[phylocomr-inputs](https://docs.ropensci.org/phylocomr/reference/phylocomr-inputs.md)
for expected input formats

## Null models

- 0 - Phylogeny shuffle: This null model shuffles species labels across
  the entire phylogeny. This randomizes phylogenetic relationships among
  species.

- 1 - Species in each sample become random draws from sample pool: This
  null model maintains the species richness of each sample, but the
  identities of the species occurring in each sample are randomized. For
  each sample, species are drawn without replacement from the list of
  all species actually occurring in at least one sample. Thus, species
  in the phylogeny that are not actually observed to occur in a sample
  will not be included in the null communities

- 2 - Species in each sample become random draws from phylogeny pool:
  This null model maintains the species richness of each sample, but the
  identities of the species occurring in each sample are randomized. For
  each sample, species are drawn without replacement from the list of
  all species in the phylogeny pool. All species in the phylogeny will
  have equal probability of being included in the null communities. By
  changing the phylogeny, different species pools can be simulated. For
  example, the phylogeny could include the species present in some
  larger region.

- 3 - Independent swap: The independent swap algorithm (Gotelli and
  Entsminger, 2003); also known as ‘SIM9’ (Gotelli, 2000) creates
  swapped versions of the sample/species matrix.

## Taxon name case

In the `sample` table, if you're passing in a file, the names in the
third column must be all lowercase; if not, we'll lowercase them for
you. If you pass in a data.frame, we'll lowercase them for your. All
phylo tip/node labels are also lowercased to avoid any casing problems

## Examples

``` r
sfile <- system.file("examples/sample_comstruct", package = "phylocomr")
pfile <- system.file("examples/phylo_comstruct", package = "phylocomr")

# from data.frame
sampledf <- read.table(sfile, header = FALSE,
  stringsAsFactors = FALSE)
phylo_str <- readLines(pfile)
ph_comdist(sample = sampledf, phylo = phylo_str)
#> # A tibble: 6 × 7
#>   name    clump1 clump2a clump2b clump4  even random
#>   <chr>    <dbl>   <dbl>   <dbl>  <dbl> <dbl>  <dbl>
#> 1 clump1    4.25    6.75    8.08   8.71  8.06   8.05
#> 2 clump2a   6.75    4.94    8.72   8.42  8.06   7.82
#> 3 clump2b   8.08    8.72    5.83   7.36  8.06   7.95
#> 4 clump4    8.71    8.42    7.36   6.94  7.88   8.24
#> 5 even      8.06    8.06    8.06   7.87  7.75   8   
#> 6 random    8.05    7.82    7.95   8.24  8      7.11
ph_comdistnt(sample = sampledf, phylo = phylo_str)
#> # A tibble: 6 × 7
#>   name    clump1 clump2a clump2b clump4  even random
#>   <chr>    <dbl>   <dbl>   <dbl>  <dbl> <dbl>  <dbl>
#> 1 clump1    2       4.17    4.83   6     4.75   4.88
#> 2 clump2a   4.17    2       6      4.33  4.5    4.62
#> 3 clump2b   4.83    6       2      3     4      3.94
#> 4 clump4    6       4.33    3      2     2      4.10
#> 5 even      4.75    4.5     4      2     6      2.62
#> 6 random    4.88    4.62    3.94   4.10  2.62   4.88
ph_comdist(sample = sampledf, phylo = phylo_str, rand_test = TRUE)
#> $obs
#>      name   clump1  clump2a  clump2b   clump4     even   random
#> 1  clump1 4.250000 6.749999 8.083335 8.708335 8.062500 8.046875
#> 2 clump2a 6.750001 4.944444 8.722219 8.416661 8.062505 7.822916
#> 3 clump2b 8.083340 8.722218 5.833330 7.361108 8.062505 7.947916
#> 4  clump4 8.708339 8.416662 7.361108 6.944441 7.875004 8.239582
#> 5    even 8.062500 8.062500 8.062496 7.874995 7.750000 8.000000
#> 6  random 8.046875 7.822917 7.947919 8.239586 8.000000 7.109375
#> 
#> $null_mean
#>      name   clump1  clump2a  clump2b   clump4     even   random
#> 1  clump1 7.252440 7.970052 7.980363 8.168694 8.065315 8.125782
#> 2 clump2a 7.970052 7.163641 8.090149 7.972109 8.059308 8.199803
#> 3 clump2b 7.980363 8.090149 7.159792 7.739324 8.075571 8.017767
#> 4  clump4 8.168694 7.972109 7.739324 7.143305 7.796583 8.023221
#> 5    even 8.065315 8.059308 8.075571 7.796583 7.295546 8.003050
#> 6  random 8.125782 8.199803 8.017767 8.023221 8.003050 7.001861
#> 
#> $null_sd
#>      name   clump1  clump2a  clump2b   clump4     even   random
#> 1  clump1 0.300401 0.238946 0.227913 0.238982 0.213497 0.256993
#> 2 clump2a 0.238946 0.327326 0.242115 0.248442 0.210321 0.269276
#> 3 clump2b 0.227913 0.242115 0.330699 0.237719 0.215237 0.250870
#> 4  clump4 0.238982 0.248442 0.237719 0.335213 0.223288 0.250092
#> 5    even 0.213497 0.210321 0.215237 0.223288 0.267322 0.236613
#> 6  random 0.256993 0.269276 0.250870 0.250092 0.236613 0.351044
#> 
#> $NRI_or_NTI
#>      name    clump1   clump2a   clump2b    clump4      even    random
#> 1  clump1  9.994772  5.105987 -0.451803 -2.258085  0.013186  0.307039
#> 2 clump2a  5.105975  6.779773 -2.610621 -1.789362 -0.015199  1.399631
#> 3 clump2b -0.451823 -2.610618  4.011082  1.591020  0.060707  0.278437
#> 4  clump4 -2.258101 -1.789366  1.591018  0.593244 -0.351212 -0.865127
#> 5    even  0.013186 -0.015177  0.060747 -0.351172 -1.700024  0.012890
#> 6  random  0.307039  1.399629  0.278423 -0.865142  0.012890 -0.306269
#> 
ph_comdistnt(sample = sampledf, phylo = phylo_str, rand_test = TRUE)
#> $obs
#>      name   clump1  clump2a  clump2b   clump4  even   random
#> 1  clump1 2.000000 4.166667 4.833334 6.000000 4.750 4.875000
#> 2 clump2a 4.166667 2.000000 6.000000 4.333333 4.500 4.625000
#> 3 clump2b 4.833333 6.000000 2.000000 3.000000 4.000 3.937500
#> 4  clump4 6.000000 4.333334 3.000000 2.000000 2.000 4.104167
#> 5    even 4.750000 4.500000 4.000000 2.000000 6.000 2.625000
#> 6  random 4.875000 4.625000 3.937500 4.104167 2.625 4.875000
#> 
#> $null_mean
#>      name   clump1  clump2a  clump2b   clump4     even   random
#> 1  clump1 4.680931 2.701601 2.704606 3.619019 3.342718 3.573821
#> 2 clump2a 2.701601 4.723554 2.981148 2.590925 3.323022 3.690906
#> 3 clump2b 2.704606 2.981148 4.724391 2.238406 3.327630 3.350779
#> 4  clump4 3.619019 2.590925 2.238406 4.679348 2.222622 3.365008
#> 5    even 3.342718 3.323022 3.327630 2.222622 4.734735 3.142728
#> 6  random 3.573821 3.690906 3.350779 3.365008 3.142728 4.680555
#> 
#> $null_sd
#>      name   clump1  clump2a  clump2b   clump4     even   random
#> 1  clump1 0.660953 0.475952 0.487436 0.605799 0.553604 0.656788
#> 2 clump2a 0.475952 0.711631 0.511779 0.456365 0.539938 0.643087
#> 3 clump2b 0.487436 0.511779 0.688361 0.405218 0.534048 0.549896
#> 4  clump4 0.605799 0.456365 0.405218 0.693797 0.392194 0.578807
#> 5    even 0.553604 0.539938 0.534048 0.392194 0.644039 0.545003
#> 6  random 0.656788 0.643087 0.549896 0.578807 0.545003 0.736845
#> 
#> $NRI_or_NTI
#>      name    clump1   clump2a   clump2b    clump4      even    random
#> 1  clump1  4.056163 -3.078181 -4.367193 -3.930317 -2.542038 -1.981126
#> 2 clump2a -3.078181  3.827201 -5.898739 -3.818014 -2.179838 -1.452516
#> 3 clump2b -4.367192 -5.898737  3.957793 -1.879470 -1.259006 -1.066967
#> 4  clump4 -3.930317 -3.818015 -1.879469  3.861858  0.567632 -1.277039
#> 5    even -2.542038 -2.179839 -1.259006  0.567632 -1.964578  0.949954
#> 6  random -1.981126 -1.452516 -1.066967 -1.277039  0.949954 -0.263888
#> 

# from files
sample_str <- paste0(readLines(sfile), collapse = "\n")
sfile2 <- tempfile()
cat(sample_str, file = sfile2, sep = '\n')
pfile2 <- tempfile()
cat(phylo_str, file = pfile2, sep = '\n')
ph_comdist(sample = sfile2, phylo = pfile2)
#> # A tibble: 6 × 7
#>   name    clump1 clump2a clump2b clump4  even random
#>   <chr>    <dbl>   <dbl>   <dbl>  <dbl> <dbl>  <dbl>
#> 1 clump1    4.25    6.75    8.08   8.71  8.06   8.05
#> 2 clump2a   6.75    4.94    8.72   8.42  8.06   7.82
#> 3 clump2b   8.08    8.72    5.83   7.36  8.06   7.95
#> 4 clump4    8.71    8.42    7.36   6.94  7.88   8.24
#> 5 even      8.06    8.06    8.06   7.87  7.75   8   
#> 6 random    8.05    7.82    7.95   8.24  8      7.11
ph_comdistnt(sample = sfile2, phylo = pfile2)
#> # A tibble: 6 × 7
#>   name    clump1 clump2a clump2b clump4  even random
#>   <chr>    <dbl>   <dbl>   <dbl>  <dbl> <dbl>  <dbl>
#> 1 clump1    2       4.17    4.83   6     4.75   4.88
#> 2 clump2a   4.17    2       6      4.33  4.5    4.62
#> 3 clump2b   4.83    6       2      3     4      3.94
#> 4 clump4    6       4.33    3      2     2      4.10
#> 5 even      4.75    4.5     4      2     6      2.62
#> 6 random    4.88    4.62    3.94   4.10  2.62   4.88
ph_comdist(sample = sfile2, phylo = pfile2, rand_test = TRUE)
#> $obs
#>      name   clump1  clump2a  clump2b   clump4     even   random
#> 1  clump1 4.250000 6.749999 8.083335 8.708335 8.062500 8.046875
#> 2 clump2a 6.750001 4.944444 8.722219 8.416661 8.062505 7.822916
#> 3 clump2b 8.083340 8.722218 5.833330 7.361108 8.062505 7.947916
#> 4  clump4 8.708339 8.416662 7.361108 6.944441 7.875004 8.239582
#> 5    even 8.062500 8.062500 8.062496 7.874995 7.750000 8.000000
#> 6  random 8.046875 7.822917 7.947919 8.239586 8.000000 7.109375
#> 
#> $null_mean
#>      name   clump1  clump2a  clump2b   clump4     even   random
#> 1  clump1 7.252440 7.970052 7.980363 8.168694 8.065315 8.125782
#> 2 clump2a 7.970052 7.163641 8.090149 7.972109 8.059308 8.199803
#> 3 clump2b 7.980363 8.090149 7.159792 7.739324 8.075571 8.017767
#> 4  clump4 8.168694 7.972109 7.739324 7.143305 7.796583 8.023221
#> 5    even 8.065315 8.059308 8.075571 7.796583 7.295546 8.003050
#> 6  random 8.125782 8.199803 8.017767 8.023221 8.003050 7.001861
#> 
#> $null_sd
#>      name   clump1  clump2a  clump2b   clump4     even   random
#> 1  clump1 0.300401 0.238946 0.227913 0.238982 0.213497 0.256993
#> 2 clump2a 0.238946 0.327326 0.242115 0.248442 0.210321 0.269276
#> 3 clump2b 0.227913 0.242115 0.330699 0.237719 0.215237 0.250870
#> 4  clump4 0.238982 0.248442 0.237719 0.335213 0.223288 0.250092
#> 5    even 0.213497 0.210321 0.215237 0.223288 0.267322 0.236613
#> 6  random 0.256993 0.269276 0.250870 0.250092 0.236613 0.351044
#> 
#> $NRI_or_NTI
#>      name    clump1   clump2a   clump2b    clump4      even    random
#> 1  clump1  9.994772  5.105987 -0.451803 -2.258085  0.013186  0.307039
#> 2 clump2a  5.105975  6.779773 -2.610621 -1.789362 -0.015199  1.399631
#> 3 clump2b -0.451823 -2.610618  4.011082  1.591020  0.060707  0.278437
#> 4  clump4 -2.258101 -1.789366  1.591018  0.593244 -0.351212 -0.865127
#> 5    even  0.013186 -0.015177  0.060747 -0.351172 -1.700024  0.012890
#> 6  random  0.307039  1.399629  0.278423 -0.865142  0.012890 -0.306269
#> 
ph_comdistnt(sample = sfile2, phylo = pfile2, rand_test = TRUE)
#> $obs
#>      name   clump1  clump2a  clump2b   clump4  even   random
#> 1  clump1 2.000000 4.166667 4.833334 6.000000 4.750 4.875000
#> 2 clump2a 4.166667 2.000000 6.000000 4.333333 4.500 4.625000
#> 3 clump2b 4.833333 6.000000 2.000000 3.000000 4.000 3.937500
#> 4  clump4 6.000000 4.333334 3.000000 2.000000 2.000 4.104167
#> 5    even 4.750000 4.500000 4.000000 2.000000 6.000 2.625000
#> 6  random 4.875000 4.625000 3.937500 4.104167 2.625 4.875000
#> 
#> $null_mean
#>      name   clump1  clump2a  clump2b   clump4     even   random
#> 1  clump1 4.680931 2.701601 2.704606 3.619019 3.342718 3.573821
#> 2 clump2a 2.701601 4.723554 2.981148 2.590925 3.323022 3.690906
#> 3 clump2b 2.704606 2.981148 4.724391 2.238406 3.327630 3.350779
#> 4  clump4 3.619019 2.590925 2.238406 4.679348 2.222622 3.365008
#> 5    even 3.342718 3.323022 3.327630 2.222622 4.734735 3.142728
#> 6  random 3.573821 3.690906 3.350779 3.365008 3.142728 4.680555
#> 
#> $null_sd
#>      name   clump1  clump2a  clump2b   clump4     even   random
#> 1  clump1 0.660953 0.475952 0.487436 0.605799 0.553604 0.656788
#> 2 clump2a 0.475952 0.711631 0.511779 0.456365 0.539938 0.643087
#> 3 clump2b 0.487436 0.511779 0.688361 0.405218 0.534048 0.549896
#> 4  clump4 0.605799 0.456365 0.405218 0.693797 0.392194 0.578807
#> 5    even 0.553604 0.539938 0.534048 0.392194 0.644039 0.545003
#> 6  random 0.656788 0.643087 0.549896 0.578807 0.545003 0.736845
#> 
#> $NRI_or_NTI
#>      name    clump1   clump2a   clump2b    clump4      even    random
#> 1  clump1  4.056163 -3.078181 -4.367193 -3.930317 -2.542038 -1.981126
#> 2 clump2a -3.078181  3.827201 -5.898739 -3.818014 -2.179838 -1.452516
#> 3 clump2b -4.367192 -5.898737  3.957793 -1.879470 -1.259006 -1.066967
#> 4  clump4 -3.930317 -3.818015 -1.879469  3.861858  0.567632 -1.277039
#> 5    even -2.542038 -2.179839 -1.259006  0.567632 -1.964578  0.949954
#> 6  random -1.981126 -1.452516 -1.066967 -1.277039  0.949954 -0.263888
#> 
```
