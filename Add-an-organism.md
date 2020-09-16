### How to add an organism

1. Annotations file: either local in the ZBrowse directory (not its annotations subdirectory), or on a remote server.

2. in the organisms subdirectory, create an organism file.  
Line 1 - the organism name  
Line 2 - its chromosome lengths  
Line 3 - location (local or remote) of its annotations file (from step 1 above)  
Line 4 - its base URL for genomic linkages (legumeinfo.org xor legumefederation.org)  

3. In www/config/datasetProperties.csv, add a line for this organism’s default dataset, following the pattern of Arabidopsis thaliana GWAS or Medicago truncatula GWAS.

4. In buildGWAS.R, add any remote GWAS URLs, specify their column names, and do any special handling.

5. In server.R,
Add the new organism and its default GWAS dataset to legumeInfo.organisms and legumeInfo.gwas respectively (near the top of the file). You only need to do the latter if its GWAS data live on a remote server.

In create_zChart, add any special handling for this organism. For example, start at the line  
`  } else if (values[[jth_ref("organism", j)]] %in% c("Medicago truncatula", "Soybean")) { # strand is '+' or '-'`  
to see how we do it for Medicago truncatula (and now Soybean).

If the annotations are local and require further parsing of the description field, do something similar to what I did for pigeonpea,  
`  if (values[[jth_ref("organism", j)]] == "Pigeonpea") {`  
`    # Extract the short description from the annotation`  
`    ...`  
`  }`  

Add the new organism to the hard-coded parts of geneToQueryTrack and abbrSpeciesName2, if necessary. To avoid the abbrSpeciesName2 issue, make the organism name its full Latin name instead of its common name, such as “Glycine max” instead of “Soybean”.
