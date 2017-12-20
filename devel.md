# Portland Metropolitan Area
## ITHIM-R Implementation (December, 2017)

For a comparison to the EXCEL workbook implementation of ITHIM we use
the `devel` branch of the _ITHIM_ repository maintained in the ITHIM
organization on Github.


```r
library("devtools")
install_github("ITHIM/ITHIM", ref="excel")
library("ITHIM")
```

### Create an ITHIM object

Next we use three files to create an ITHIM R object.


```r
activeTransportFile <- system.file("activeTravelOHAS.csv", package = "ITHIM")
GBDFile <- system.file("portland-burden-sgy-reformatted.csv", package = "ITHIM")
FFile <- system.file("F.portland.11_21_2017.csv", package = "ITHIM")

ITHIM.baseline <- createITHIM( activeTransportFile = activeTransportFile, GBDFile = GBDFile, FFile = FFile)
```

### Adjustment to Walk/Bike Relative Means

In the OHAS study we excluded the first two age classes and so we insert
these values found in the EXCEL workbook.  An adjustment is made to
ageClass 8 cycling values as well because the values in the data are
zero.


```r
Rwt <- ITHIM.baseline@parameters@Rwt
Rwt[1,] <- c(0.4305,0.3471)
Rwt[2,] <- c(0.4934,0.4814)

Rct <- ITHIM.baseline@parameters@Rct
Rct[1,] <- c(0.2935,0.1231)
Rct[2,] <- c(1.3194,0.8278)
Rct[8,] <- c(0.1,0.1)
```

### Update to Baseline Object
Now we update the ITHIM object with the mean travel times provided by
Metro, along with: _cv_ (coefficient of variation of active transport
time) and _muNonTravel_ (overall mean leisure activity).


```r
ITHIM.baseline <- update(ITHIM.baseline, list(
                                             muwt = 47.2061,
                                             Rwt = Rwt,
                                             muct = 15.0722,
                                             Rct = Rct,
                                             cv = 1.6483,
                                             quantiles = c(0.1,0.3,0.5,0.7,0.9),
                                             EXCEL = TRUE
                                             ))
```


### Scenarios
Now we construct four scenarios by updating the mean walk and cycle
times.


```r
ITHIM.2040.nobuild <-     update(ITHIM.baseline, list(muwt = 44.91, muct = 17.82, cv = 1.6475))
ITHIM.2027.constrained <- update(ITHIM.baseline, list(muwt = 46.21, muct = 17.04, cv = 1.6467))
ITHIM.2040.constrained <- update(ITHIM.baseline, list(muwt = 46.41, muct = 18.85, cv = 1.6437))
ITHIM.2040.strategic <-   update(ITHIM.baseline, list(muwt = 46.37, muct = 18.57, cv = 1.6442))

ITHIM.scenario.list <- list(
    ITHIM.2027.constrained = ITHIM.2027.constrained,
    ITHIM.2040.nobuild = ITHIM.2040.nobuild,
    ITHIM.2040.constrained = ITHIM.2040.constrained,
    ITHIM.2040.strategic = ITHIM.2040.strategic
)
```
### Percent Disease Burden Reduction

To tabulate the percent change in disease burden across all scenarios
we use the function _superTabulate_ and output the results to _results.csv_


```r
results.df <- superTabulate(ITHIM.baseline, ITHIM.scenario.list)
write.csv(results.df, file = "./results.csv", quote = FALSE, row.names = FALSE)
head(results.df)
```

```
##                   vision      disease sex  ageClass burdenType value
## 1 ITHIM.2027.constrained BreastCancer   M ageClass1     deaths     0
## 2 ITHIM.2027.constrained BreastCancer   M ageClass2     deaths     0
## 3 ITHIM.2027.constrained BreastCancer   M ageClass3     deaths     0
## 4 ITHIM.2027.constrained BreastCancer   M ageClass4     deaths     0
## 5 ITHIM.2027.constrained BreastCancer   M ageClass5     deaths     0
## 6 ITHIM.2027.constrained BreastCancer   M ageClass6     deaths     0
```

#### Session Info

```r
sessionInfo()
```

```
## R version 3.3.1 (2016-06-21)
## Platform: x86_64-apple-darwin15.6.0 (64-bit)
## Running under: OS X 10.11.6 (El Capitan)
## 
## locale:
## [1] en_US.UTF-8/en_US.UTF-8/en_US.UTF-8/C/en_US.UTF-8/en_US.UTF-8
## 
## attached base packages:
## [1] stats     graphics  grDevices utils     datasets  methods   base     
## 
## other attached packages:
##  [1] ITHIM_0.6.0     bindrcpp_0.2    reshape2_1.4.3  abind_1.4-5     forcats_0.2.0   stringr_1.2.0  
##  [7] dplyr_0.7.4     purrr_0.2.4     readr_1.1.1     tidyr_0.7.2     tibble_1.3.4    ggplot2_2.2.1  
## [13] tidyverse_1.2.1 devtools_1.12.0 knitr_1.17     
## 
## loaded via a namespace (and not attached):
##  [1] Rcpp_0.12.14     cellranger_1.1.0 compiler_3.3.1   git2r_0.15.0     plyr_1.8.4       bindr_0.1       
##  [7] tools_3.3.1      digest_0.6.12    lubridate_1.7.1  jsonlite_1.5     evaluate_0.10.1  memoise_1.0.0   
## [13] nlme_3.1-128     gtable_0.2.0     lattice_0.20-33  pkgconfig_2.0.1  rlang_0.1.4      psych_1.7.8     
## [19] cli_1.0.0        rstudioapi_0.7   curl_3.0         parallel_3.3.1   haven_1.1.0      xml2_1.1.1      
## [25] withr_1.0.2      httr_1.3.1       hms_0.3          grid_3.3.1       glue_1.2.0       R6_2.2.2        
## [31] readxl_1.0.0     foreign_0.8-66   modelr_0.1.1     magrittr_1.5.0   scales_0.4.1     rvest_0.3.2     
## [37] assertthat_0.2.0 mnormt_1.5-5     colorspace_1.2-7 stringi_1.1.6    lazyeval_0.2.1   munsell_0.4.3   
## [43] broom_0.4.3      markdown_0.8     crayon_1.3.4
```






