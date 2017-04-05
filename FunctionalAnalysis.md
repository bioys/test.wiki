## About:  
**GainLossGOenrichment** is [Gene Ontology(GO) enrichment analysis](http://geneontology.org/page/go-enrichment-analysis) program for GainLossMapper estimated gain-loss genes in species tree each nodes.
Over-representated or under-representated gain-loss gene functional trends can be easily analyzed and it helps understanding of gene gain-loss contribution to adaptative evolution.  

## System requirements:  
GainLossGOenrichment is written in **Perl**, **R**.  

Running on **Linux OS (8 ~ 9 GB memory required)**. 

Dependent program requires **Python2.X** environment.  

Tested on Ubuntu16.04 environment.  

## Software dependencies:  
**User must install InterProScan, EggNOG-mapper, GOstats.**  

- [InterProScan](https://www.ebi.ac.uk/interpro/about.html) [Required Install] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/24451626))  
  Annotate gene function using protein domain similarity.  

- [EggNOG-mapper](https://github.com/jhcepas/eggnog-mapper) [Required Install] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/26582926))  
  Annotate gene function using protein ortholog sequence similarity.  

- [GOstats](https://www.bioconductor.org/packages/release/bioc/html/GOstats.html) [Required Install] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/17098774))  
  Analyze over or under represented GO enrichment by hypergeometric test.

- [parallel](https://www.gnu.org/software/parallel/) [Bundled: v20170222]  
  O. Tange (2011): GNU Parallel - The Command-Line Power Tool, ;login: The USENIX Magazine, February 2011:42-47.  
  Running multi-process in parallel. 

## Installation:
**GainLossGOenrichment is bundled with GainLossMapper.**  

### Install InterProScan:  
Download the latest version of InterProScan from [here](https://www.ebi.ac.uk/interpro/download.html).  
After downloading, add a InterProScan(interproscan.sh) path to PATH.  

### Install EggNOG-mapper:   
Download the EggNOG-mapper from [here](https://github.com/jhcepas/eggnog-mapper).  
After downloading, setting diamond database following the instructions and add a EggNOG-mapper(emapper.py) path to PATH.  

### Install GOstats:  
Run following command in R console.  

    > source("http://bioconductor.org/biocLite.R")  
    > biocLite(c("GOstats","GSEABase"), dependencies=TRUE)  

**GOstats Install Tips (Ubuntu16.04)**  
Following programs required to preinstall.

    $ sudo apt-get install g++ gfortran libblas-dev liblapack-dev libzzip-dev zlib1g-dev libcurl4-openssl-dev libxml2-dev libssl-dev  

## Command usage:  


