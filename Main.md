# GainLossMapper - Mapping whole genome gene gain-loss events

Author: Yuki Shimoyama

Last updated: March 24, 2017.

## About:
Organisms gain-loss genes in evolutionary process and
gene gain-loss is considered to be one of the fundamental driving forces of adaptative evolution.
To elucidate gene gain-loss contribution to organisms adaptative evolution,
I developped automated software pipeline **GainLossMapper** which mapping
whole genome gene gain-loss events using AnGST DTL(Duplication-Transfer-Loss) reconciliation method.

![GainLossImage](https://github.com/bioys/test/wiki/images/all_gain_loss.png)  
**Fig. Whole genome gene gain-loss mapping example result**  
(1) NodeID, (2) TotalGeneNumber, (3) GainNunmber, (4) LossNumber are mapped in species tree each nodes.  
Gene gain-loss data are mapped in newick format species tree bootstrap field and visualized using SeaView.

## Contents:

- [System requirements](#system-requirements)
- [Software dependencies](#software-dependencies)
- [Installation](#installation)
- [Command usage](#command-usage)
- [Command option](#command-option)
- [Example usage](#example-usage-mycoplasma-genome-datas)
- [Output](#output)
- [Functional analysis (optional)](#functional-analysis-optional---linux-os-only)
- [License](#license)

## System requirements:
GainLossMapper is written in **Perl** and running on **Linux OS**, **Mac OS X**.

Dependent program requires **Python2.X** environment.

Tested on Ubuntu 16.04, CentOS 7.6, Mac OS X El Capitan 10.11.6 environments.

## Software dependencies:  
**User must install only BioPerl.** Other dependent programs are bundled with GainLossMapper.  

- [BioPerl](http://bioperl.org/) [Required Install] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/12368254))  
  Enable use utility bioinformatics Perl modules.   

- [OrthoMCL](http://orthomcl.org/common/downloads/software/unsupported/v1.4/) [Bundled: v1.4] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/12952885))  
  Cluster ortholog gene familiy groups.

- [BLAST+ (blastp, makeblastdb)](http://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/) [Bundled: v2.5.0] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/20003500))   
  Search homolog sequences against sequence database.   

- [mcl](http://micans.org/mcl/) [Bundled: v14-137] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/11917018))   
  A cluster algorithm for graphs.   

- [mafft](http://mafft.cbrc.jp/alignment/software/) [Bundled: v7.309] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/23329690))  
  Align multiple sequences.

- [trimAl](http://trimal.cgenomics.org/downloads) [Bundled: v1.4] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/19505945))  
  Trimming non-conserved alignment region.

- [SeaView](http://doua.prabi.fr/software/seaview) [Bundled: v4.6.1] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/19854763))  
  Manipulate phylogenetic tree information.  

- [FastTree](http://www.microbesonline.org/fasttree/) [Bundled: v2.1.9] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/20224823))  
  Reconstruct phylogenetic tree by approximately Maximum-Likeliwood method.

- [RAxML](https://github.com/stamatak/standard-RAxML) [Bundled: v8.2.9] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/24451623))  
  Reconstruct phylogenetic tree by Maximum-Likeliwood method.

- [AnGST](https://github.com/almlab/angst) [Bundled] \([PubMed](https://www.ncbi.nlm.nih.gov/pubmed/21170026))  
  Infer gene gain-loss event by parsimonious DTL reconciliation.

- [parallel](https://www.gnu.org/software/parallel/) [Bundled: v20170222]  
  O. Tange (2011): GNU Parallel - The Command-Line Power Tool, ;login: The USENIX Magazine, February 2011:42-47.  
  Running multi-process in parallel.    

## Installation:

### Install BioPerl

Ubuntu (Debian distribution):

	$ sudo apt-get install bioperl

CentOS (RedHat distribution):

	$ sudo yum install cpanminus
	$ cpanm Bio::Perl --sudo

Mac OS X:

	$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
	$ brew install cpanminus
	$ cpanm Bio::Perl --sudo  

### Install GainLossMapper
Download GainLossMapper from [here](https://github.com/yksmym/GainLossMapper/archive/master.zip).

If git is installed, you can also download GainLossMapper by following command.

	$ git clone https://github.com/yksmym/GainLossMapper.git

After downloading GainLossMapper, Add a GainLossMapper program path to PATH.  

Add following line to '.bashrc' text file in your home directory.

	export PATH=$PATH:[GainLossMapper_program_path]

## Command usage:  

    $ GainLossMapper -in [genome_directory] -tree [species_tree_file] -out [output_directory]  

| Argument | Description |  
|--------- | ----------- |  
| [genome_directory]  | Target species genome protein fasta or genbank files directory <br>(Files suffix must be \*.fa, \*.faa, \*.fasta, \*.gb, \*.gbk) |  
| [species_tree_file] | Newick format target species rooted tree file |  
| [output_directory]  | Output directory path |  

**Input data Caution**  
(1) Input genome files prefix and species tree OTU must be completely match  
(2) Species name mustn't contain '_'(underscore) and '.'(colon) character  

**Computational time depends on total gene number of target species and bootstrap number.**  

## Command option:   

    -in            Input fasta or genbank format files directory   
                   (Files suffix must be *.fa|*.faa|*.fasta|*.gb|*.gbk)  
    -tree          Input newick format rooted species tree file  
    -out           Output directory  
    -seqtype       Gene tree sequence type [default: 'protein' | 'nucleotide']  
                   ('nucleotide' option requires genbank format file)   
    -evalue        OrthoMCL evalue cutoff           [default: 1e-5]  
    -pmatch        OrthoMCL percent match cutoff    [default: 50]
    -pident        OrthoMCL percent identity cutoff [default: 0]  
    -inflation     OrthoMCL inflation parameter     [default: 1.5]  
    -dup           DTL reconciliation dup score [default: 2.0]  
    -los           DTL reconciliation los score [default: 1.0]  
    -hgt           DTL reconciliation hgt score [default: 3.0]  
    -raxml         Use RAxML instead of FastTree  
    -bootstrap|-b  Bootstrap number [default: 100]  
    -processor|-p  Processor number [default: 'max processor number']  
    -force|-f      Overwrite output directory [default: OFF]  
    -quiet|-q      No screen output [default: OFF]  
    -help|-h       Show help  
    -man           Show manual  

    Required options: '-in', '-tree', '-out'  

## Example usage (*Mycoplasma* genome datas):  

### Example1:  
Mapping *Mycoplasma* species gene gain-loss events using **protein** gene tree.  

    $ GainLossMapper -in ./example/fasta -tree ./example/Mycoplasma.phb -out ./result1  

- **./example/fasta** contains 7 genome protein fasta files   
MGenitalium.faa, MGallisepticum.faa, MTestudinis.faa, MPirum.faa, MPneumoniae.faa, MImitans.faa, MAlvi.faa

- **./example/Mycoplasma.phb** is newick format rooted species tree file   
((MGenitalium:0.13,MPneumoniae:0.13):0.37,((MImitans:0.024,MGallisepticum:0.026):0.30,(MTestudinis:0.22,(MAlvi:0.11,MPirum:0.098):0.12):0.10):0.056);

### Example2:  
Mapping *Mycoplasma* species gene gain-loss events using **nucleotide** gene tree.   
(nucleotide gene tree option is efficient for closely relative species gain-loss analysis)

    $ GainLossMapper -in ./example/genbank -tree ./example/Mycoplasma.phb -out ./result2 -seqtype nucleotide  

- **./example/genbank** contains 7 genome genbank files   
MGenitalium.gbk, MGallisepticum.gbk, MTestudinis.gbk, MPirum.gbk, MPneumoniae.gbk, MImitans.gbk, MAlvi.gbk  
('-seqtype nucleotide' option requires genbank format files)

- **./example/Mycoplasma.phb** is newick format rooted species tree file   

## Output:  
Output directory contains 7 result directories.  

| Directory name | Description |  
| -------------- | ----------- |  
| 01_fasta              | Target species name tagged genome fasta files |
| 02_orthomcl           | OrthoMCL gene groups clustering result |
| 03_groups_fasta       | All gene groups fasta files |
| 04_dtl_reconciliation | All gene groups DTL reconciliation result |
| 05_hgt_info           | Putative HGT result between target species |
| 06_gain_loss_node     | Gain-loss gene number result in species tree each nodes |
| 07_gain_loss_map      | Gain-loss gene number mapped tree result |

## Functional analysis (Optional - Linux OS only):  
Additionally, I developped gain-loss gene functional analysis program using GO(Gene Ontology) enrichment information.
This [GO enrichment analysis](http://geneontology.org/page/go-enrichment-analysis) can easily run using **GainLossGOenrichment**. See details in [wiki]().　　

## License:
GainLossMapper is free software, released under GNU General Public License version3 (GPL-3.0).
