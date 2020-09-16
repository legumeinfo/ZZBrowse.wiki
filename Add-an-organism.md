### How to add an organism

1. Add its annotations file: either local in the ZBrowse directory (not its annotations subdirectory), or on a remote server.

2. In the organisms subdirectory, create an organism file.  
Line 1 - the organism display name  
Line 2 - its chromosome lengths, either numeric or in the form _name_:_length_  
Line 3 - forms of the organism name: Genus species,G.species,Gensp  
Line 4 - location (local or remote) of its annotations file (from step 1 above)  
Line 5 - chromosome prefix for annotations  
Line 6 - base URL for Services API genomic linkage queries  
Line 7 - chromosome name format, for sending chromosome-based queries to the Genome Context Viewer  
Line 8 - tags for constructing annotations table: strand column name, forward strand code, reverse strand code, start-of-gene column name, end-of-gene column name, URL format, gene id column name (to plug into URL format), gene name column name, chromosome column name, gene description column name  

3. In www/config/datasetProperties.csv, add a line for this organism's default dataset, following the pattern of Arabidopsis thaliana GWAS or Medicago truncatula GWAS.

4. In buildGWAS.R, add any remote GWAS URLs, specify their column names, and do any special handling.

5. In server.R,
Add the new organism and its default GWAS dataset to legumeInfo.organisms and legumeInfo.gwas respectively (near the top of the file). You only need to do the latter if its GWAS data live on a remote server.

6. In zChart.R, if the annotations are local and require further parsing of the description field, do something similar to what I did for pigeonpea,  
`  if (values[[jth_ref("organism", j)]] == "Pigeonpea") {`  
`    # Extract the short description from the annotation`  
`    ...`  
`  }`
