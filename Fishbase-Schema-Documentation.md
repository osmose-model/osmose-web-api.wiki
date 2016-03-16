The purpose of this project is to extract available marine life traits (e.g. fish, marine mammals) to help efficiently create a ecologically inspired OSMOSE simulation configuration.

For now, Fishbase and Sealifebase are targeted as sources for trait information. To access this data, [rOpenSci's fishbaseapi](https://github.com/ropensci/fishbaseapi). 

One of the tangible outcomes of this project is that we enhanced publicly available documentation for (parts of) the fishbase schema and shared this with the rOpenSci fishbase api project (see [discussion](https://github.com/jhpoelen/fb-osmose-bridge/issues/27)).

At time of writing (2016-03-16), the following tables now have "human readable" descriptions:

table name | link to json 
--- | ---
popgrowth | [popgrowth](https://fishbase.ropensci.org/docs/popgrowth/)
poplw | [poplw](https://fishbase.ropensci.org/docs/poplw/)
popchar | [popchar](https://fishbase.ropensci.org/docs/popchar/)
popqb | [popqb](https://fishbase.ropensci.org/docs/popqb/)
fecundity | [fecundity](https://fishbase.ropensci.org/docs/fecundity/)
spawning | [spawning](https://fishbase.ropensci.org/docs/spawning/)
maturity | [maturity](https://fishbase.ropensci.org/docs/maturity/)
