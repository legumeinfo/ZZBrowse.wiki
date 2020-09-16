### How to add an organism

1. In the organisms subdirectory, create an organism file.  
Line 1 - the organism display name  
Line 2 - its chromosome lengths, either numeric or in the form _name_:_length_  
Line 3 - forms of the organism name: Genus species,G.species,Gensp  
Line 4 - location (local or remote) of its annotations file  
Line 5 - chromosome prefix for annotations  
Line 6 - base URL for Services API genomic linkage queries  
Line 7 - chromosome name format, for sending chromosome-based queries to the Genome Context Viewer  
Line 8 - tags for constructing annotations table: strand column name, forward strand code, reverse strand code, start-of-gene column name, end-of-gene column name, URL format, gene id column name (to plug into URL format), gene name column name, chromosome column name, gene description column name  

2. Make sure the annotations file(s) exists where you indicated in line 4.

3. In www/config/datasetProperties.csv, add a line for this organism's default dataset.

4. In buildAnnotations.R `build.annotations()`, add any special handling for converting chromosome names to integer. (TODO: simplify this)

5. In buildGWAS.R, add any remote GWAS URLs, specify their column names, and do any special handling.

6. In server.R,
If applicable, add the new organism and its default GWAS dataset to `legumeInfo.organisms` (? TODO: investigate eliminating this) and `legumeInfo.gwas` or `lis.datastore.gwas` (near the top of the file). You only need to do the latter if its GWAS data live on a remote server.

7. In zChart.R, if the annotations are local and require further parsing of the description field, do something similar to what I did for pigeonpea,  
`  if (values[[jth_ref("organism", j)]] == "Pigeonpea") {`  
`    # Extract the short description from the annotation`  
`    ...`  
`  }`
