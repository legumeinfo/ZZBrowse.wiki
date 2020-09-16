# ZBrowse

### Weblog post about our enhancements

http://dev.lis.ncgr.org:50003/en/blog/2020/07/20/zbrowse/  
(TODO: post on legumefederation.org)

### Original ZBrowse manuals

Ziegler (2015) Zbrowse.  
This comes with ZBrowse (as ZBrowseDocumentation.pdf), or  
https://github.com/baxterlabZbrowse/ZBrowse

Ziegler GR, Hartsock RH, Baxter I. (2015) Zbrowse: an interactive GWAS results browser. _PeerJ Computer Science_ 1:e3  
https://doi.org/10.7717/peerj-cs.3

### Required R packages
(beyond those that came with the original ZBrowse)  
jsonlite  
Rsamtools  
shinyjs  
stringi  


### Manage tab

In the original ZBrowse, the user had to specify the organism by hand, but now we infer the correct organism from the dataset.

Append to Current Dataset  
If checked, this combines all requested traits (local and remote) into the currently selected dataset. (I prefer doing it this way.)  
If unchecked, it ignores the current dataset, loads each trait into a separate dataset, and displays one of these. (This is the default, for consistency with the original ZBrowse.)

The default (Medicago truncatula GWAS and Arabidopsis thaliana GWAS) datasets contain no traits (at first), allowing you to stock them (with Append to Current Dataset checked) from local or remote files.

Local Trait Files: Browse button  
For “Javascript security reasons”, there appears to be no way to clear the display of which local files are scheduled to be loaded. However, changing the dataset should correctly clear the local file list in the background.


server.R  
(where the bulk of the action is)

jth_ref()  
The cleanest way (that I could think of) to parametrize the code by species. For example,  
 `input[[jth_ref("datasets", 1)]]` and `input$datasets` are identical, and  
 `input[[jth_ref("datasets", 2)]]` and `input$datasets2` are identical. This is a property of R lists.

values <- reactiveValues()  
values stores reactive quantities such as values$organism that are not part of reactive input or output.

observe()  
Code in an observe() block gets executed when the user changes any reactive quantity (input$xxx, output$xxx, values$xxx) mentioned within it.  
See the Shiny documentation for more details on reactive programming.

loadRemoteData()  
Analogous to loadUserData() which is for local GWAS files.

gChart = the Manhattan plot in the Whole Genome view  
pChart = the Manhattan plot in the Chromosome view  
zChart = the forward and reverse genes plot in the Chromosome view  

microSyntenySearch, geneToQueryTrack, provideMultipleURLs, doClickOnLine  
These strings contain the Javascript code to invoke when the user clicks on a gene in a zChart. Be careful, R cannot detect Javascript errors due to subtle things like missing semicolons!  
Currently there are three possibilities for doClickOnLine:  
1. If the Genomic Linkage box is checked and we clicked on a gene in the organism 1 zChart, do the genomic linkages query.
Otherwise (organism 2 or the Genomic Linkage box is unchecked), we want to launch a URL for the selected gene:  
2. If the gene’s URL refers to the Legume Information System (for now, this only applies to Medicago truncatula), query LIS for all available URLs and let the user launch them from a dialog box.  
3. Otherwise, the gene has a single URL. Launch it.

Genomic linkage query results  
The code starts near the end of the file, at  
`  observe({`  
`    # Handle and display genomic linkage query results`  
`    ...`  
I found it easier to handle the results in R instead of Javascript, as the latter was able to update only certain elements of the user interface.  
  results1 = list of neighboring genes from organism 1  
  results2 = list of related genes from organism 2  

Gene family colors  
A successful genomic linkage query returns nf gene families common to the two organisms. We map them to nf colors, uniformly distributed along a rainbow color scheme from red to magenta.
  Advantage: as the rainbow has a familiar order, the user easily notices when the corresponding genes of organism 2 are “out of order” relative to organism 1.
  Disadvantage: for large nf, the colors of neighboring highlighted genes may be too similar to distinguish.


### New files
(added since the original ZBrowse)

buildAnnotations.R  
Reads the genome annotations from a (local or remote) GFF3 file.

buildGWAS.R  
Reads a “dataset” (GWAS data frame) from remote GWAS files.

common.R  
Common code

gChart.R  
Whole Genome view - Manhattan plot

pChart.R  
Chromosome view - Manhattan plot

servicesAPI.R  
Services API code

zChart.R  
Chromosome view - Genes on forward and reverse strands
