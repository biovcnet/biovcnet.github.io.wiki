## Suggested prerequisites for this topic
* [A working Unix environment](https://github.com/biovcnet/biovcnet.github.io/wiki/1.-Setting-up-a-local-Linux-(or-Unix)-environment) (though practice environments are available for lessons below)
* [Experience with the command line](https://github.com/biovcnet/biovcnet.github.io/wiki/TOPIC%3A-Unix)

# Overview

* **[Lesson 1](#lesson-1-----what-is-metagenomics)**: What is metagenomics?
* **[Lesson 2](#lesson-2----taxonomic-classification-using-k-mers)**: Taxonomic classification using k-mers
* **[Lesson 3](#lesson-3----taxonomic-classification-using-minhash-sketches)**: Taxonomic Classification using MinHash sketches
* **[Lesson 4](#lesson-4----read-mapping-and-read-taxonomic-classification)**: Read mapping and read taxonomic classification
* **[Lesson 5](#lesson-5----genome-and-metagenome-assembly)**: Genome and Metagenome Assembly
* **[Lesson 6](#lesson-6----binning-metagenome-assembled-genomes)**: Binning Metagenome-assembled Genomes
* **[Lesson 7](#lesson-7----bin-evaluation)**: Bin Evaluation

# Lessons
## Lesson 1 --  What is metagenomics?
### Introductory material
Date posted:  15 April 2020  
Author(s):  Dr. Eric Collins  
Instructor(s):  Dr. Eric Collins
* What kinds of questions can metagenomics be used to answer?
* Is metagenomics right for me?
* Yay! You got data! Now what?

[Content](https://github.com/biovcnet/topic-metagenomics/raw/master/Lesson-1/Metagenomics_Lesson_1.pdf) | [Video presentation](https://youtu.be/EkmuvRQ2tWw)

### Interactive material -- Quality Control using FastQC and MultiQC
Date posted:  15 April 2020  
Author(s): Dr. Alexis Marshall  
Instructor(s): Dr. Alexis Marshall  

[Bash script](https://github.com/biovcnet/topic-metagenomics/blob/master/Lesson-1/Demo1.1_fastqc_multiqc.sh) | [Video presentation](https://www.youtube.com/watch?v=7jRTyfdIXLo) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-qc/master?urlpath=lab)

Primary tools/programs used:
* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) - FastQC is a quality control tool for high throughput sequence data.
    * [Citation](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [MultiQC](https://multiqc.info/) - MultiQC is a quality control summary tool for high throughput sequence data.
    * [Citation](http://dx.doi.org/10.1093/bioinformatics/btw354)

---

## Lesson 2 -- Taxonomic Classification using k-mers

### Introductory material
Date posted:  18 April 2020  
Author(s):  Dr. Eric Collins  
Instructor(s):  Dr. Eric Collins  
* The power of k-mers
* Choosing a k-mer classifier

[Content](https://github.com/biovcnet/topic-metagenomics/raw/master/Lesson-2/Metagenomics%20Lesson%202.pdf) | [Video presentation](https://www.youtube.com/watch?v=MpScSM_d3Vo)

### Interactive material -- Taxonomic Classification and Adapter Trimming using k-mers
Date posted:  18 April 2020  
Author(s): Dr. Eric Collins  
Instructor(s): Dr. Eric Collins    

[Bash script](https://github.com/biovcnet/topic-metagenomics/blob/master/Lesson-2/Demo2.1_kraken2_bbduk_krona.sh) | [Video presentation](https://www.youtube.com/watch?v=HqPiWvjIrew) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-qc/master?urlpath=lab)

Primary tools/programs used:
* [bbtools](https://jgi.doe.gov/data-and-tools/bbtools/) - BBTools is a suite of fast, multithreaded bioinformatics tools designed for analysis of DNA and RNA sequence data
    * [Citation](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0185056)
* [kraken2](https://github.com/DerrickWood/kraken2)
    * [Citation](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1891-0)
* [krona](https://github.com/marbl/Krona/wiki)

### Interactive material -- Taxonomic Classification and Adapter Trimming using k-mers
Date posted:  20 April 2020  
Author(s): Dr. Ella Sieradzki  
Instructor(s): Dr. Ella Sieradzki  

[Bash script](https://github.com/biovcnet/topic-metagenomics/blob/master/Lesson-2/Demo2.2_trimmomatic) | [Video presentation](https://www.youtube.com/watch?v=Q4UU6k13090) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-qc/master?urlpath=lab)

Primary tools/programs used:
* [fastqc](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [multiqc](https://multiqc.info/)
* [trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)

---

## Lesson 3 -- Taxonomic Classification using MinHash sketches

### Introductory material
Date posted:  22 April 2020  
Author(s):  Dr. Eric Collins  
Instructor(s):  Dr. Eric Collins  

* The Jaccard Index
* How does MinHash work?
* How do Bloom filters work?
* Choosing a MinHash sketcher  

[Content](https://github.com/biovcnet/topic-metagenomics/raw/master/Lesson-3/Metagenomics_Lesson_3.pdf) | [Video presentation](https://www.youtube.com/watch?v=6LfPzwe9dO8)

### Interactive material -- Taxonomic Classification using sourmash and sendsketch, and quality trimming using bbduk
Date posted:  23 April 2020  
Author(s):  Dr. Eric Collins  
Instructor(s):  Dr. Eric Collins  

[Bash Script](https://github.com/biovcnet/topic-metagenomics/blob/master/Lesson-3/Demo3.1_sourmash_bbduk_sendsketch.sh) | [Video presentation](https://www.youtube.com/watch?v=RJC0gvWxqF4) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-qc/master?urlpath=lab)

Primary tools/programs used:
* [sourmash](https://sourmash.readthedocs.io/en/latest/)
* bbtools

---

## Lesson 4 -- Read mapping and read taxonomic classification

### Introductory material
Date posted:  
Author(s):  Dr. Luis Valentin and Dr. Ella Sieradzki  
Instructor(s):  Dr. Luis Valentin and Dr. Ella Sieradzki    

* How does mapping work?
* Choosing a metagenomic read mapper
* The Burrows-Wheeler transform and using bowtie2

[Content](https://github.com/biovcnet/topic-metagenomics/raw/master/Lesson-4/Metagenomics_Lesson_4.pdf)


### Interactive material -- Mapping reads with bbtools
Date posted:  27 April 2020  
Author(s):  Dr. Ella Sieradzki  
Instructor(s):  Dr. Ella Sieradzki  
 
[Bash script](https://github.com/biovcnet/topic-metagenomics/blob/master/Lesson-4/bbmap_tutorial.sh) | [Video presentation](https://youtu.be/RU-kU8Ei6Gk) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-assembly/master?urlpath=lab)

Primary tools/programs used:
* bbtools

### Interactive material -- Taxonomic classification of reads
Date posted:  5 May 2020  
Author(s):  Dr. Ella Sieradzki  
Instructor(s):  Dr. Ella Sieradzki  

[Video presentation](https://www.youtube.com/watch?v=AKWYVTga0Ug&list=PL4K-daRUS2A9kPIMSuEIOODwt5YK3OMuv&index=14) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-assembly/master?urlpath=lab)

Primary tools/programs used:
* [Kaiju](http://kaiju.binf.ku.dk/)
* [Centrifuge](https://ccb.jhu.edu/software/centrifuge/manual.shtml)

---

## Lesson 5 -- Genome and Metagenome Assembly

### Introductory material
Date posted:  14 May 2020  
Author(s):  Dr. Eric Collins and Dr. Ben Tully
Instructor(s):  Dr. Eric Collins  

* Considerations for approaching assembly and necessary coverage
* Differences between assembler types  

[Content](https://github.com/biovcnet/topic-metagenomics/blob/master/Lesson-5/Metagenomics_Lesson_5_Assembly.pdf) | [Video presentation](https://youtu.be/Fr66vvLlJiU)

### Interactive material -- Isolate Genome Assembly with SPAdes
Date posted:  14 May 2020  
Author(s):  Dr. Eric Collins  
Instructor(s):  Dr. Eric Collins  

[Bash Script](https://github.com/biovcnet/topic-metagenomics/blob/master/Lesson-5/Demo5.1_spades.sh) | [Video presentation](https://youtu.be/DO7X9bWi684) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-assembly/master?urlpath=lab)

---

## Lesson 6 -- Binning Metagenome-assembled Genomes

### Introductory material
Date posted:  6 June 2020  
Author(s):  Dr. Daan Speth
Instructor(s):  Dr. Daan Speth  

* Introduction to the principles of metagenome binning
* Highlighted tools: Metabat, BinSanity, DAS Tool
* Discussion of alternative approaches for community deconvolution  

[Content](https://github.com/biovcnet/topic-metagenomics/tree/master/Lesson-6) | [Video presentation](https://youtu.be/g4T1xwO9yvI)

### Demonstration -- Overview of tools used in binning
Date posted:  6 June 2020  
Author(s):  Dr. Daan Speth  
Instructor(s):  Dr. Daan Speth  

[Video presentation](https://youtu.be/q9U0uTFRsl4)

Primary tools/programs used:
* [MetaBat](https://bitbucket.org/berkeleylab/metabat/src/master/)
    * [Citation](https://peerj.com/articles/7359/)
* [BinSanity](https://github.com/edgraham/BinSanity/)
    * [Citation](https://peerj.com/articles/3035/)
* [DAS Tool](https://github.com/cmks/DAS_Tool)
    * [Citation](https://www.nature.com/articles/s41564-018-0171-1)

---

## Lesson 7 -- Bin Evaluation

### Introductory material
Date posted:  3 August 2020  
Author(s):  Dr. Daan Speth
Instructor(s):  Dr. Daan Speth  

* Introduction to the principles of metagenome binning
* Highlighted tools: Metabat, BinSanity, DAS Tool
* Discussion of alternative approaches for community deconvolution  

[Content](https://github.com/biovcnet/topic-metagenomics/tree/master/Lesson-7) | [Video presentation](https://youtu.be/g4T1xwO9yvI)

### Demonstration -- CheckM Evaluation
Date posted:  3 August 2020  
Author(s):  Dr. Daan Speth  
Instructor(s):  Dr. Daan Speth  

[Content](https://github.com/biovcnet/bvcn-binder-checkm) | [Video presentation](https://youtu.be/DO7X9bWi684) | [![Binder](https://gesis.mybinder.org/v2/gh/biovcnet/bvcn-binder-trinity/master?urlpath=lab)

Primary tools/programs used:
* [CheckM](https://github.com/Ecogenomics/CheckM)
    * [Citation](http://genome.cshlp.org/content/25/7/1043.short)

---

# Extended resources and publications