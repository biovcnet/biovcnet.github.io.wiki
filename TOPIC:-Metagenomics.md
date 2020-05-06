# Metagenomics
## Suggested prerequisites for this topic
* [A working Unix environment](https://github.com/biovcnet/biovcnet.github.io/wiki/1.-Setting-up-a-local-Linux-(or-Unix)-environment)
* [Experience with the command line](https://github.com/biovcnet/biovcnet.github.io/wiki/2.-Using-the-Command-line)

# Overview
This topic will cover:
* how to use shotgun metagenomic sequencing technologies to answer biological questions
* the methodologies used to perform metagenomic studies on the taxonomy, function, evolution, and ecology of microorganisms
* the intricacies of the specific tools and databases that can used for varying levels of specificity.

# Lessons

---

## Lesson 1 --  What is metagenomics?

### Introductory material
Date posted:  15 April 2020  
Author(s):  Dr. Eric Collins
Instructor(s):  Dr. Eric Collins
* What kinds of questions can metagenomics be used to answer?
* Is metagenomics right for me?
* Yay! You got data! Now what?

[Content](https://github.com/biovcnet/topic-metagenomics/raw/master/Lesson-1/Metagenomics_Lesson_1.pdf) | [Video presentation](https://youtu.be/EkmuvRQ2tWw)

Primary tools/programs used:
* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) - FastQC is a quality control tool for high throughput sequence data.
    * [Citation](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [MultiQC](https://multiqc.info/) - MultiQC is a quality control summary tool for high throughput sequence data.
    * [Citation](http://dx.doi.org/10.1093/bioinformatics/btw354)


### Interactive material -- Quality Control using FastQC and MultiQC
Date posted:  15 April 2020  
Author(s): Dr. Alexis Marshall  
Instructor(s): Dr. Alexis Marshall  

[Bash script](https://github.com/biovcnet/topic-metagenomics/blob/master/Lesson-1/Demo1.1_fastqc_multiqc.sh) | [Video presentation](https://www.youtube.com/watch?v=7jRTyfdIXLo) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-qc/master?urlpath=lab)

Primary tools/programs used:
* fastqc
* multiqc

---

## Lesson 2 -- Taxonomic Classification using k-mers

### Introductory material
Date posted:  18 April 2020  
Author(s):  Dr. Eric Collins  
Instructor(s):  Dr. Eric Collins  
* The power of k-mers
* Choosing a k-mer classifier

[Content](https://github.com/biovcnet/topic-metagenomics/raw/master/Lesson-2/Metagenomics%20Lesson%202.pdf) | [Video presentation](https://www.youtube.com/watch?v=MpScSM_d3Vo)

Primary tools/programs used:
* [bbtools](https://jgi.doe.gov/data-and-tools/bbtools/) - BBTools is a suite of fast, multithreaded bioinformatics tools designed for analysis of DNA and RNA sequence data
    * [Citation](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0185056)


### Interactive material -- Taxonomic Classification and Adapter Trimming using k-mers
Date posted:  18 April 2020  
Author(s): Dr. Eric Collins  
Instructor(s): Dr. Eric Collins    

[Bash script](https://github.com/biovcnet/topic-metagenomics/blob/master/Lesson-2/Demo2.1_kraken2_bbduk_krona.sh) | [Video presentation](https://www.youtube.com/watch?v=HqPiWvjIrew) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-qc/master?urlpath=lab)

Primary tools/programs used:
* kraken2
* bbduk
* krona

### Interactive material -- Taxonomic Classification and Adapter Trimming using k-mers
Date posted:  20 April 2020  
Author(s): Dr. Ella Sieradzki  
Instructor(s): Dr. Ella Sieradzki  

[Bash script](https://github.com/biovcnet/topic-metagenomics/blob/master/Lesson-2/Demo2.2_trimmomatic) | [Video presentation](https://www.youtube.com/watch?v=Q4UU6k13090) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-qc/master?urlpath=lab)

Primary tools/programs used:
* fastqc
* multiqc
* trimmomatic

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
* sourmash
* sendsketch
* bbduk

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
* bbmap
* bbwrap
* bbsplit

### Interactive material -- Taxonomic classification of reads
Date posted:  05 May 2020  
Author(s):  Dr. Ella Sieradzki  
Instructor(s):  Dr. Ella Sieradzki  

[Video presentation](https://www.youtube.com/watch?v=AKWYVTga0Ug&list=PL4K-daRUS2A9kPIMSuEIOODwt5YK3OMuv&index=14) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-assembly/master?urlpath=lab)

Primary tools/programs used:
* Kaiju
* Centrifuge

---

# Planned Lessons

---

## Lesson 5 -- Assembly
* [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-assembly/master?urlpath=lab)
* How does sequence assembly work?
* What is a deBruijn graph?
* Choosing an assembler
* Demo using tadpole, megahit, SPAdes, etc.
* + Error correction using BayesHammer/SPAdes, tadpole, etc.

## Lesson 6 -- Assembly Quality and Statistics
* [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/metagenomics-binder-assembly/master?urlpath=lab)
* How do you determine the quality of an assembly?
* Choosing an assembly quality metric
* Demo using QUAST, etc.

## Lesson 7 -- Assembly Visualization
* What is an assembly graph useful for?
* Demo using Bandage

## Lesson 8 -- Binning
* How does metagenomic binning work?
* Choosing a metagenomic binner
* Demo using metabat2, CONCOCT, etc.

## Lesson 9 -- Evaluating bins
* What are single-copy core genes?
* Choosing a bin evaluation tool
* Demo using CheckM, etc.

## Lesson 10 -- Phylogenomics
* What are single-copy core genes?
* Basics of sequence alignment
* Basics of phylogenetic tree construction
* Demo using GToTree, GTDBtk, etc.

## Lesson 11 -- Workflows (Putting it all together)
* A review of existing workflows
* Why you probably shouldn’t invent your own workflow
* What to do when you inevitably decide to invent your own workflow anyway
* Demo using SnakeMake, Nextflow, etc.

## Lesson 12 -- Workflows: Online Portals
* Anvi’o
* MGnify
* MG-RAST
* Galaxy
* JGI
* Cyverse
* KBase
* etc

# Extended resources and publications