### Extract data category of all stocks from 2017

```r
## install.packages("devtools")
## devtools::install_github("ices-tools-prod/icesSD")

library(icesSD)
sd <- getSD()
cats <- sd[sd$ActiveYear==2017,
           c("DataCategory","StockKeyLabel","SpeciesCommonName","ExpertGroup")]
cats
```
