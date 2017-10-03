Welcome to the icesSD wiki!

Here's an example that extracts the data category of all stocks from 2017:

```r
library(icesSD)
sd <- getSD()
cats <- sd[sd$ActiveYear==2017,
           c("DataCategory","StockKeyLabel","SpeciesCommonName","ExpertGroup")]
cats
```
