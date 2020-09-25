### How to add an organism

1. In the organisms subdirectory, create an organism file.  
Line 1 - the organism display name  
Line 2 - its chromosome lengths, either numeric or in the form _name_:_length_  
Line 3 - forms of the organism name: Genus species,G.species,Gensp  
Line 4 - location (local or remote) of its annotations file  
Line 5 - chromosome name formats: (1) format for display, (2) full format in annotations file, (3) regex format for validating chromosome names returned by the Genome Context Viewer  
Line 6 - base URL for Services API genomic linkage queries  
Line 7 - tags for constructing annotations table: strand column name, forward strand code, reverse strand code, start-of-gene column name, end-of-gene column name, URL format for returning gene links, gene id column name (to plug into URL format), gene name column name, chromosome column name, gene description column name  

2. Make sure the annotations file exists where you indicated in line 4.

3. In www/config/datasetProperties.csv, add a line for this organism's default dataset.

4. In buildGWAS.R, add any remote GWAS URLs, specify their column names, and do any special handling.

For those on the LIS data store,  
(a) Add it to lis.datastore.gwas in server.R  
(b) Add its lis.datastore.info in build.GWAS

5. In server.R,
If applicable, add the new organism and its default GWAS dataset to `legumeInfo.organisms` (? TODO: investigate eliminating this) and `legumeInfo.gwas` or `lis.datastore.gwas` (near the top of the file). You only need to do the latter if its GWAS data live on a remote server.

6. GWAS data files: there must be a chromosome column whose name starts with "chr" (case-insensitive).