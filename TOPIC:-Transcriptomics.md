## Suggested prerequisites for this topic

* [A working Unix environment](https://github.com/biovcnet/biovcnet.github.io/wiki/1.-Setting-up-a-local-Linux-(or-Unix)-environment) (though practice environments are available for lessons below)
* [Experience with the command line](https://github.com/biovcnet/biovcnet.github.io/wiki/TOPIC%3A-Unix)

# Overview

* **[Lesson 1](#lesson-1----introduction-to-transcriptomics)**: Introduction to Transcriptomics
* **[Lesson 2](#lesson-2----rrna-depletion-wet-lab-and-in-silico)**: rRNA depletion methods
* **[Lesson 3](#lesson-3----read-counting-with-htseq-count)**: Read Counting with htseq-count
* **[Lesson 4](#Lesson-4----RNA-assembly-with-Trinity)**: RNA assembly with Trinity

# Lessons
## Lesson 1 -- Introduction to Transcriptomics

### Introductory Material
Date posted: 22 April 2020  
Author(s): Arkadiy Garber  
Instructor(s): Arkadiy Garber  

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
Author(s): Arkadiy Garber  
Instructor(s): Arkadiy Garber  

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
Author(s): Arkadiy Garber  
Instructor(s): Arkadiy Garber  

[Video presentation](https://www.youtube.com/watch?v=AKWYVTga0Ug&list=PL4K-daRUS2A9kPIMSuEIOODwt5YK3OMuv&index=14) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-assembly/master?urlpath=lab)

---

## Lesson 3 -- Read counting with htseq-count

### Introductory Material
Date posted: 15 June 2020  
Author(s): Arkadiy Garber  
Instructor(s): Arkadiy Garber  

* Generating count tables: where this is in the RNA seq pipeline
* The HTSeq framework
* comparison to other read counting tools

[Content](https://github.com/biovcnet/topic-transcriptomics/blob/master/Lesson-3-slides.pdf) | [Video presentation](https://youtu.be/7A5IgfZd0rM)

### Interactive material
Date posted: 15 Juen 2020  
Author(s): Arkadiy Garber  
Instructor(s): Arkadiy Garber

* htseq-count
* read mapping paramaters
* count table output

[Content](https://github.com/biovcnet/bvcn-binder-htseq) | [Video presentation](https://youtu.be/3n0ncYz5TlM) | [![Binder](https://mybinder.org/badge_logo.svg)](https://gesis.mybinder.org/binder/v2/gh/Arkadiy-Garber/bvcn-binder-htseq/master?urlpath=lab)

Primary tools/programs used:
* [htseq-count](https://htseq.readthedocs.io/en/release_0.11.1/count.html)
    * [Citation](https://academic.oup.com/bioinformatics/article/31/2/166/2366196)

---

## Lesson 4 -- RNA assembly with Trinity

### Interactive material
Date posted: 2 Auguest 2020  
Author(s): Arkadiy Garber Dr. Alexis Marshall, Dr. Ella Sieradzki  
Instructor(s): Dr. Alexis Marshall  

* Read QC and assessment prior to assembly
* rRNA depletion
* Trinity

[Content](https://github.com/biovcnet/bvcn-binder-trinity/blob/master/README.md) | [Video presentation](https://youtu.be/midCCiARfBA) | [![Binder](https://mybinder.org/badge_logo.svg)](https://gesis.mybinder.org/v2/gh/biovcnet/bvcn-binder-trinity/master?urlpath=lab)

Primary tools/programs used:
* [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
    * [Citation](http://www.nature.com/nbt/journal/vaop/ncurrent/abs/nbt.1883.html)

---

# Extended resources and publications
* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) - FastQC is a quality control tool for high throughput sequence data. - [Citation](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [MultiQC](https://multiqc.info/) - MultiQC is a quality control summary tool for high throughput sequence data. - [Citation](http://dx.doi.org/10.1093/bioinformatics/btw354)
    * [See the Demo for FastQC/MultiQC as part of the Metagenomic topic](https://github.com/biovcnet/topic-metagenomics#demo-11-quality-control-using-fastqc-and-multiqc)
