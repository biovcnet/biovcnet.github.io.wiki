## Suggested prerequisites for this topic

* [Experience with R](https://github.com/biovcnet/biovcnet.github.io/wiki/TOPIC:-R)
* [Experience with the command line](https://github.com/biovcnet/biovcnet.github.io/wiki/2.-Using-the-Command-line)
* [Setting Up Qiime2 in Cyverse](https://github.com/biovcnet/topic-amplicons/blob/master/Lesson03a/setting.up.md) | [Video tutorial](https://youtu.be/zNdho4gwZ9M)


# Overview

* **[Lesson 1](#lesson-1----introduction-to-amplicons)**: Introduction to Amplicons
* **[Lesson 2](#lesson-2----a-longer-discussion-of-amplicons)**: A longer discussion of Amplicons
* **[Lesson 3a](#lesson-3a----qiime2--dada2)**: Analyzing amplicon data with DADA2 in Qiime2
* **[Lesson 3b](#lesson-3b----rstudio--dada2-using-decipher-for-taxonomic-classification)**: RStudio + DADA2 using DECIPHER for taxonomic classification
* **[Lesson 4](#lesson-4----preparing-output-from-amplicon-pipelines-for-analysis)**: Preparing Output from Amplicon Pipelines for Analysis
* **[Lesson 5](#lesson-5----ordination-part-1)**: Ordination - Linked with [Lesson 8 in Topic R](https://github.com/biovcnet/biovcnet.github.io/wiki/TOPIC:-R#lesson-8----ordination)

# Lessons
## Lesson 1 -- Introduction to Amplicons

### Introductory Material
Date posted: 11 April 2020  
Author(s): Dr. Liz Suter and Dr. Sarah Hu  
Instructor(s):  Dr. Liz Suter and Dr. Sarah Hu  

* What are amplicons?
* What are the different pipelines for processing amplicon data?
* What are the available methods for producing count tables?

[Content](https://github.com/biovcnet/topic-amplicons/blob/master/Lesson01/AmpliconsLesson1.pdf) | [Video presentation](https://www.youtube.com/watch?v=XDdmSb2BvqY&feature=youtu.be)

---

## Lesson 2 -- A Longer Discussion of Amplicons

### Coffee Hour
Date posted: 15 April 2020  
Author(s): Dr. Liz Suter, Dr. Ben Tully, Dr. Mike Lee, Dr. Ella Sieradzki, Dr. Chris Trivedi, Dr. Sarah Hu
Instructor(s):  Dr. Liz Suter, Dr. Ben Tully, Dr. Mike Lee, Dr. Ella Sieradzki, Dr. Chris Trivedi, Dr. Sarah Hu

An informal discussion among instructors about topics such as:  

* What are your preferred workflows for analyzing amplicons?
* What are your opinions on certain caveats associated with amplicon analyses?

[Video Presentation](https://www.youtube.com/watch?v=egkCswqQMWM&feature=youtu.be)

Discussion of particular questions can be found at the following times in the lesson:  

* [How important is it to use ASVs over OTUs?](https://youtu.be/egkCswqQMWM?t=51)
  	* [Callahan et al. 2017](https://www.nature.com/articles/ismej2017119)- values of AVS over OTUs
 	* Summary of that paper’s main points at Happy Belly Bioinformatics [here](https://astrobiomike.github.io/misc/amplicon_and_metagen#a-note-on-otus-vs-asvs)
* [Is it still acceptable to use a 454 dataset?](https://youtu.be/egkCswqQMWM?t=504)
* [Are -omics approaches replacing amplicon approaches?](https://youtu.be/egkCswqQMWM?t=632)
* [Should we delete singletons?](https://youtu.be/egkCswqQMWM?t=1060)
	* [Edgar 2017](https://peerj.com/articles/3889/): Evidence that 97% clustering falsely inflates singletons
* [Have there been any recent advances for getting enough DNA from low biomass samples?](https://youtu.be/egkCswqQMWM?t=1313)
	* Some kit options for [50ng input](https://sequencing.roche.com/en/products-solutions/by-category/library-preparation/dna-library-preparation/kapa-hyperplus.html ) and [1ng input](https://emea.illumina.com/products/by-type/sequencing-kits/library-prep-kits/nextera-xt-dna.html)
	* It's important to account for contamination when working with low biomass! A [blog post](https://rosekantor.github.io/blog/2020-04-11-decontaminating-amplicon-seq-data) from Rose Kantor's website.
* [What kind of server do you use for running your amplicon pipeline?](https://youtu.be/egkCswqQMWM?t=1478)
* [What does your typical amplicon workflow look like?](https://youtu.be/egkCswqQMWM?t=1679)
* [Is there a difference between calling DADA2 in Qiime2 vs calling it on its own?](https://youtu.be/egkCswqQMWM?t=2106)
* [Which interface do you use for running your code?](https://youtu.be/egkCswqQMWM?t=2196)
* [How do you manage and store your data?](https://youtu.be/egkCswqQMWM?t=2426)
	* [SRA](https://www.ncbi.nlm.nih.gov/sra)
	* [Figshare](https://figshare.com/)
	* [Dryad](https://datadryad.org/stash)
	* [github](https://github.com/) repository
	* [Zenodo](https://zenodo.org/)
	* [OSF](https://osf.io/)
* [How do you treat your count tables to account for the way that high throughput sequencing ‘collects’ data (ie. as relative abundances rather than absolute counts)?](https://youtu.be/egkCswqQMWM?t=2908)

---

## Lesson 3 -- Pipelines for 16S rRNA Analyses 

### Lesson 3a -- QIIME2 + DADA2
**Prerequirements:**

- [Prepare the Happy Belly data for QIIME2](https://github.com/biovcnet/topic-amplicons/blob/master/Lesson03a/organize.data.md)  
- [Set up the Cyverse Discovery Environment](https://github.com/biovcnet/topic-amplicons/blob/master/Lesson03a/setting.up.md) | [Video](https://youtu.be/zNdho4gwZ9M)

Date posted: 25 May 2020   
Author(s): Dr. Liz Suter  
Instructor(s):  Dr. Liz Suter
* Example analysis of 16S rRNA amplicon data using DADA2 implemented in Qiime2

[Content](https://github.com/biovcnet/topic-amplicons/tree/master/Lesson03a) | [Video presentation](https://youtu.be/2kvdLbbKcJc)

### Lesson 3b -- RStudio + DADA2 (using DECIPHER for taxonomic classification)
**Prerequirements:**

- [Miniconda](https://docs.conda.io/en/latest/miniconda.html) in order to use cutadapt from the command line 

Date posted: 7 June 2020    
Author(s): Dr. Christopher Trivedi  
Instructor(s):  Dr. Christopher Trivedi
* DADA2 pipeline in RStudio using DECIPHER and idTaxa for taxonomy assignment

[Content](https://github.com/biovcnet/topic-amplicons/tree/master/Lesson03b) | [Video presentation](https://youtu.be/NzHc8HFEtlw)

---

## Lesson 4 -- Preparing Output from Amplicon Pipelines for Analysis

### Demonstration
Date posted:  22 June 2020  
Author(s):  Dr. Liz Suter  
Instructor(s):  Dr. Liz Suter  

* Importing files into R
* Removing contamination
* Checking sequencing depth with rarefaction curves
* Removing singletons
* Normalization
* Exporting formatted files from R

[Content](https://github.com/biovcnet/topic-amplicons/tree/master/Lesson04) | [Video presentation](https://youtu.be/LJZn25EiHDo)


---

## Lesson 5 -- Ordination

### Lesson 5a
### Demonstration
Date posted:  26 June 2020  
Author(s):  Dr. Liz Suter  
Instructor(s):  Dr. Liz Suter  

* R crossover tutorial, see [Topic R Lesson 8 for more](https://github.com/biovcnet/biovcnet.github.io/wiki/TOPIC:-R#lesson-8----ordination-part-1)
* Using the output from Qiime2 analysis in Lesson 4
* Import ASV table into phyloseq
* Explore functionality of phyloseq: making tree, re-rooting tree, bar plot of taxa
* Ordinations with phyloseq: PCoA, weighted UniFrac PCoA, NMDS

[Content](https://github.com/biovcnet/topic-R/tree/master/Lesson-8) | [Video presentation](https://youtu.be/OHIL1TDLLt0)

Primary tools/programs used:
* [phyloseq](https://joey711.github.io/phyloseq/)
   * [Citation](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0061217)

---

### Lesson 5b - Part 2
### Demonstration
Date posted:  7 July 2020  
Author(s):  Dr. Sarah Hu  
Instructor(s):  Dr. Sarah Hu  

[Content](https://github.com/biovcnet/topic-R/tree/master/Lesson-8b) | [Video presentation - Part 1](https://youtu.be/lSgwJBPW88k) | [Video presentation - Part 2](https://youtu.be/1cMqmKGBP1U)

---

# Extended Resources and Publications
* [QIIME2](https://qiime2.org/), [mothur](https://mothur.org/), [DADA2](https://benjjneb.github.io/dada2/index.html), [phyloseq](https://joey711.github.io/phyloseq/), and [vegan](https://cran.r-project.org/web/packages/vegan/vignettes/intro-vegan.pdf) documentation
* Tutorials
     * [Riffomonas](http://www.riffomonas.org/minimalR/) from Pat Schloss's group
     * [Mike Lee's workflow using DADA2 and phyloseq in R](https://astrobiomike.github.io/amplicon/dada2_workflow_ex)
     * [Vegan tutorial](https://peat-clark.github.io/BIO381/veganTutorial.html)
* GUI options
     * [DNA Subway: Purple Line](https://dnasubway.cyverse.org/)
