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

### Manage tab

In the original ZBrowse, the user had to specify the organism by hand, but now we infer the correct organism from the dataset.

Append to Current Dataset  
If checked, this combines all requested traits (local and remote) into the currently selected dataset. (I prefer doing it this way.)  
If unchecked, it ignores the current dataset, loads each trait into a separate dataset, and displays one of these. (This is the default, for consistency with the original ZBrowse.)

The default (Medicago truncatula GWAS and Arabidopsis thaliana GWAS) datasets contain no traits (at first), allowing you to stock them (with Append to Current Dataset checked) from local or remote files.

Local Trait Files: Browse button  
For “Javascript security reasons”, there appears to be no way to clear the display of which local files are scheduled to be loaded. However, changing the dataset should correctly clear the local file list in the background.
