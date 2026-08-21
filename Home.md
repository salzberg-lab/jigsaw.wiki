# JIGSAW<br>gene prediction using multiple sources of evidence

## Overview

JIGSAW is a program designed to use the output from gene finders, splice site prediction programs
and sequence alignments to predict gene models. The program provides an automated way to take
advantage of the many succsessful methods for computational gene prediction and can provide
  
JIGSAW is available for all species. We have tested JIGSAW on Human, Rice (*Oryza sativa*),
*Arabidopsis thaliana*, *C. elegans, Brugia malayi*, *Cryptococcus neoformans*, *Entamoeba
histolytica*, *Theileria parva*, *Aspergillus fumigatus*, *Plasmodium falciparum* and *Plasmodium
yoelii*.  
  
**UPDATE!**  
The linear combiner option is now available in the current JIGSAW software distribution. This allows
JIGSAW to be run without the use of training data. A weight is assigned to each evidence source, and
gene predictions are based on a weighted voting scheme, yielding the best 'consensus' predictions.  
  
Predictions are now available for the ENCODE regions in
[Human](ftp://ftp.ccb.jhu.edu/pub/software/jigsaw/jigsaw_ucsc.gtf) and viewable as custom tracks in the
[UCSC Human Genome Browser](https://genome.ucsc.edu/cgi-bin/hgTracks?db=hg17&position=chr10:55153818-55653818&hgt.customText=jigsaw_ucsc.gtf)  
Predictions available for the [Human genome](ftp://ftp.ccb.jhu.edu/pub/software/jigsaw/jigsaw_human.gtf)
and viewable as custom tracks in the 
[UCSC Human Genome Browser](https://genome.ucsc.edu/cgi-bin/hgTracks?db=hg17&position=chr10:55153818-55653818&hgt.customText=jigsaw_human_ucsc.gtf)  
  
## Accuracy

| Prediction Program | Gene Sensitivity | Gene Precision | Exon Sensitivity | Exon Precision | Nucleotide Sensitivity | Nucleotide Precision |
|--------------------:|-----------------:|---------------:|-----------------:|----------------:|-----------------------:|---------------------:|
| JIGSAW | 59% | 66% | 87% | 89% | 90% | 98% |
| [Ensembl](https://genome.ucsc.edu/cgi-bin/hgTrackUi?hgsid=64273376&c=chr7&g=ensGene) | 62% | 50% | 85% | 80% | 85% | 95% |
| [UCSC KnownGene track](https://genome.ucsc.edu/cgi-bin/hgTrackUi?hgsid=64273376&c=chr7&g=knownGene) | 65% | 38% | 84% | 77% | 82% | 93% |

<div align="center">Table 1</div>

The results in Table 1 measure accuracy of JIGSAW, Ensembl and cDNA alignments from the UCSC genome
browser in Human. The test is made up of 1563 genes. JIGSAW uses the output from Ensembl and the
cDNA alignments along with many other evidence sources available in the UCSC genome database,
including other gene finders and expression evidence.  Sensitivity measures the percentage of true
genes (exons/nucleotides) that the program finds.  Precision measures the percentage of the
program's predicted genes (exons/nucleotides) that are correct.  

| Prediction Program | Correct Genes | Missed Genes | Correct Exons | Missed Exons | Nucleotide Sensitivity |
|--------------------:|--------------:|-------------:|--------------:|-------------:|-----------------------:|
| JIGSAW | 54% | 3% | 86% | 4% | 97% |
| [FgenesH](https://www.softberry.com) | 42% | 4% | 80% | 8% | 95% |
| [GeneMark.hmm](https://opal.biology.gatech.edu/GeneMark) | 26% | 5% | 51% | 28% | 76% |
  
<div align="center">Table 2</div>
  
The results in Table 2 measure accuracy of JIGSAW, FgenesH and GeneMark.hmm in *Oryza sativa*. The
test set includes 5,595 genes from 26,827 exons. JIGSAW uses the output from FgenesH, GlimmerR,
GeneMark.hmm, Genscan and splice site predictions from GeneSplicer, sequence alignments from a
protein database and sequence alignments from the TIGR gene indices.  

| Prediction Program | Correct Genes | Missed Genes | Correct Exons | Missed Exons | Nucleotide Sensitivity |
|--------------------:|--------------:|-------------:|--------------:|-------------:|-----------------------:|
| JIGSAW | 78% | 1% | 93% | 3% | 98% |
| [TwinScan](https://genes.cs.wustl.edu) | 67% | 1% | 87% | 4% | 96% |
| [GeneMark.hmm](https://opal.biology.gatech.edu/GeneMark) | 45% | 2% | 79% | 5% | 96% |
| [Genscan](https://genes.mit.edu/GENSCAN.html) | 37% | 2% | 75% | 10% | 92% |
| [GlimmerM](https://www.tigr.org/software/glimmerm) | 32% | 1% | 71% | 9% | 93% |  
  
<div align="center">Table 3</div>
  
The results in Table 3 measure the accuracy of gene prediction programs in *Arabidopsis thaliana*.
The test set includes 1,783 genes from 7,510 exons. JIGSAW uses output from the other gene
prediction programs listed in the table, an earlier version of GlimmerM, splice site predictions
from GeneSplicer, sequence alignments from a protein database and sequence alignments from the 
[TIGR gene indices](https://www.tigr.org/tdb/tgi).  
  
## Using JIGSAW

A training set is given to JIGSAW, which consists of example output from an automated gene structure
annotation pipeline along with sequence coordinates of known genes. JIGSAW compares the pipeline's
predicted genes to the example known genes to record the prediction accuracy of each combination of
evidence. A non-linear model is built to estimate the accuracy of the different combinations of
evidence found in new data. JIGSAW pieces together gene structure models most likely to be accuracte
based on statistics collected in the training set.  
JIGSAW predicts gene models for a user supplied genomic sequence. The main interface is a simple
"evidence list" file, which lists the file names of each prediction program's output, file format
and the type of evidence. JIGSAW reads several coordinate based file formats including
[GFF](https://www.sanger.ac.uk/Software/formats/GFF/).  
  
## System requirements

JIGSAW is developed in C++ and compiles using GNU gcc 3.2 or newer.    
To download and compile use the following commands:

```
git clone https://github.com/salzberg-lab/jigsaw/
cd jigsaw/src/main
make
cp jigsaw ../../bin/
ls ../../bin/
``` 

This software is 
<a href="https://opensource.org/">OSI Certified Open Source Software<img src="https://upload.wikimedia.org/wikipedia/commons/c/c0/Osi_standard_logo.png" alt="OSI Approved" width="60"></a>


## Documentation

The distribution includes documentation on how to get started. Included in the distrubtion is a
tutorial demonstrating step by step the process of training and running JIGSAW. The tutorial is
available online [HERE](ftp://ftp.ccb.jhu.edu/pub/software/jigsaw/README_tutorial).  
  
## Software development documentation

[Library API](ftp://ftp.ccb.jhu.edu/pub/software/jigsaw/api/lib_api)    
[Application API](ftp://ftp.ccb.jhu.edu/pub/software/jigsaw/api/app_api)  

## References

J.E. Allen, W.H. Majoros, M. Pertea, and S.L. Salzberg.  
[JIGSAW, GeneZilla, and GlimmerHMM: puzzling out the features of human genes in the ENCODE regions](https://genomebiology.com/2006/7/S1/S9).  
*Genome Biology* 2007, 7(Suppl):S9.  
  
J. E. Allen and S. L. Salzberg. 
[JIGSAW: integration of multiple sources of evidence for gene prediction.](https://bioinformatics.oxfordjournals.org/cgi/reprint/21/18/3596.pdf) 
*Bioinformatics* 21(18): 3596-3603, 2005.  
  
J. E. Allen, M. Pertea and S. L. Salzberg. 
[Computational gene prediction using multiple sources of evidence.](ftp://ftp.ccb.jhu.edu/pub/software/jigsaw/cpaper.pdf) 
*Genome Research*, 14(1), 2004.  

## Acknowledgements

Development of JIGSAW was supported in part by the [NIH](https://www.nih.gov/) grant RO1-LM06845 to SLS.  
  
## Contact Information

You can contact us about JIGSAW at: [jeallen@umiacs.umd.edu](mailto:jeallen@umiacs.umd.edu?subject=JIGSAW)
