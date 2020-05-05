# Transcriptomics
## Suggested prerequisites for this topic

* [A working Unix environment](https://github.com/biovcnet/biovcnet.github.io/wiki/1.-Setting-up-a-local-Linux-(or-Unix)-environment)
* [Experience with the command line](https://github.com/biovcnet/biovcnet.github.io/wiki/2.-Using-the-Command-line)

# Overview

This topic will cover: 
* An overview of transcriptomics and metatranscriptomics
* Lessons covering various applications, including:
    * Wetlab and _in silico_ rRNA depletion
    * Recovery/removal of rRNA from metatranscriptomic data

# Lessons

Lessons can be found at the following [BVCN Repository](https://github.com/biovcnet/topic-transcriptomics)

---

## Lesson 1 -- Introduction to Transcriptomics

### Introductory Material
Date posted: 22 April 2020  
Author(s): Dr. Arkadiy Garber  
Instructor(s): Dr. Arkadiy Garber  

* What is a transcriptome?
* Case studies using transcriptomics:
  * Differential gene expression
  * Gene expression by community (metatranscriptomics)
  * Combining metatranscriptomics and metagenomics
* General transcriptomic pipeline overview
* Transcript assemblers and read aligners

[Content](https://github.com/biovcnet/topic-transcriptomics/blob/master/Lesson-1-slides.pdf) | [Video presentation](https://www.youtube.com/watch?v=P6mB9CEVVR8&feature=youtu.be)

## Lesson 2 -- rRNA depletion (wet lab and in silico)

### Introductory Material
Date posted: 27 April 2020  
Author(s): Dr. Arkadiy Garber  
Instructor(s): Dr. Arkadiy Garber  

* Why remove rRNA from you RNA samples?
* Various wet-lab rRNA depletion methods:
  * NEBNext rRNA depletion using RNase H
  * NEBNext mRNA enrichment using magnetic beads
  * DIY method using probes and streptavidin-coated magnetic beads
  * DASH: using Cas9 to remove unwatned high-abundance sequences
  * Illumina RiboZero kits
* Brief SortMeRNA intro

[Content](https://github.com/biovcnet/topic-transcriptomics/blob/master/Lesson-2-slides.pdf) | [Video presentation](https://www.youtube.com/watch?v=ZsXssq8b6o4&feature=youtu.be)

### Interactive material
Date posted: 27 April 2020  
Author(s): Dr. Arkadiy Garber  
Instructor(s): Dr. Arkadiy Garber  

[Video presentation](https://www.youtube.com/watch?v=GreyzZ5J0xo&feature=youtu.be) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/Arkadiy-Garber/bcvn-binder-sortmerna/master?urlpath=lab)


# Extended resources and publications
* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) - FastQC is a quality control tool for high throughput sequence data. - [Citation](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [MultiQC](https://multiqc.info/) - MultiQC is a quality control summary tool for high throughput sequence data. - [Citation](http://dx.doi.org/10.1093/bioinformatics/btw354)
    * [See the Demo for FastQC/MultiQC as part of the Metagenomic topic](https://github.com/biovcnet/topic-metagenomics#demo-11-quality-control-using-fastqc-and-multiqc)
