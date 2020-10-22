## Suggested prerequisites for this topic
* [A working Unix environment](https://github.com/biovcnet/biovcnet.github.io/wiki/1.-Setting-up-a-local-Linux-(or-Unix)-environment) (though practice environments are available for lessons below)
* [Experience with the command line](https://github.com/biovcnet/biovcnet.github.io/wiki/TOPIC%3A-Unix#Lesson-1----An-introduction-to-the-Unix-like-command-line)

# Overview
* **[Lesson 1](#Lesson-1----How-to-predict-open-reading-frames-on-DNA)**: How to predict open reading frames on DNA?
* **[Lesson 2](#Lesson-2----Inferring-function-from-homologous-matches)**: Inferring function from homologous matches
* **[Lesson 3](#Lesson-3----Function-from-position-sensitive-models)**: Function from position-sensitive models
* **[Lesson 4](#Lesson-4----HMM-based-annotation---FeGenie-Introduction)**: HMM-based annotation - FeGenie Introduction
* **[Lesson 5](#Lesson-5----Targeted-HMM-based-annotation)**: Targeted HMM-based annotation
* **[Lesson 6](#Lesson-6----Kyoto-Encyclopedia-of-Genes-and-Genomes---KEGG)**: Kyoto Encyclopedia of Genes and Genomes - KEGG
* **[Lesson 7](#Lesson-7----Predicting-Secondary-Metabolites-with-AntiSMASH)**: Predicting Secondary Metabolites with AntiSMASH
* **[Lesson 8](#Lesson-8----Pseudogene-prediction-using-Pseudo-Finder)**: Pseudogene prediction using Pseudo-Finder

# Lessons
## Lesson 1 -- How to predict open reading frames on DNA
### Introductory material
Date posted: 9 April 2020  
Author(s): Dr. Benjamin Tully  
Instructor(s): Dr. Benjamin Tully  
* Tools for predicting open reading frames for Bacteria and Archaea
* Tools for predicting open reading frames for Eukaryotes
* Converting open reading frames to predicted proteins

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-1/Lesson-1.pdf) | [Video presentation](https://youtu.be/uGjjN-q7N2E)
### Interactive material
Date posted: 9 April 2020  
Author(s): Dr. Benjamin Tully  
Instructor(s): Dr. Benjamin Tully  
* Use Prodigal to predict microbial proteins

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-1/README.md) | [Video presentation](https://youtu.be/on2fZveY8sU) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/topic-functional-annotation/master?urlpath=lab)

Primary tools/programs used:
 * [Prodigal](https://github.com/hyattpd/Prodigal)
 * [GeneMarkS-2](http://exon.gatech.edu/GeneMark/index.html)
 * [Braker](https://github.com/Gaius-Augustus/BRAKER)
 * [Maker](http://www.yandell-lab.org/software/maker.html)

---

## Lesson 2 -- Inferring function from homologous matches
### Introductory material
Date posted: 18 April 2020  
Author(s): Dr. Benjamin Tully  
Instructor(s): Dr. Benjamin Tully  
* Difference between homolog and ortholog?
* Tools for homology based functional annotation

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-2/Lesson-2.pdf) | [Video presentation](https://youtu.be/sOFoytKXrHA)

### Interactive material
Date posted: 9 April 2020  
Author(s): Dr. Benjamin Tully  
Instructor(s): Dr. Benjamin Tully  
* Use BLAST+ and DIAMOND
* Interpret similarity based results  

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-2/README.md) | [Video presentation](https://youtu.be/u81xc86ifM8) | [![Binder](https://mybinder.org/badge_logo.svg)](http://mybinder.org/v2/gh/biovcnet/functional-annotation-lesson-2-binder/master?urlpath=lab)  

Primary tools/programs used:
 * [BLAST+](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download)
 * [DIAMOND](https://github.com/bbuchfink/diamond)

---

## Lesson 3 -- Function from position-sensitive models
### Introductory material
Date posted: 1 May 2020  
Author(s): Dr. Benjamin Tully, Dr. Adelaide Rhodes  
Instructor(s): Dr. Benjamin Tully  
* How do position-sensitive models work?
* How to use a position-sensitive model to interpret function

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-3/Lesson-3.pdf) | [Video presentation](https://youtu.be/sIqPpmadiRg)

### Interactive material
Date posted: 1 May 2020  
Author(s): Dr. Benjamin Tully, Dr. Adelaide Rhodes  
Instructor(s): Dr. Benjamin Tully  
* Use HMMER
* Interpret HMM search results  

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-3/README.md) | [Video presentation](https://youtu.be/sbDjLR0LvjU) | [![Binder](https://mybinder.org/badge_logo.svg)](http://mybinder.org/v2/gh/biovcnet/functional-annotation-lesson-3-binder/master?urlpath=lab)  

Primary tools/programs used:
 * [HMMER](http://hmmer.org/)

---

## Lesson 4 -- HMM-based annotation - FeGenie Introduction 
### Introductory material
Date posted: 5 May 2020   
Author(s): Arkadiy Garber   
Instructor(s): Arkadiy Garber   
* Describe the process for making HMM to detected iron-related proteins
* How FeGenie works

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-4/FeGenie%20intro%20and%20tutorial.pdf) | [Video presentation](https://www.youtube.com/watch?v=sp5ZDcHaYOc)

### Interactive material
Date posted: 5 May 2020   
Author(s): Arkadiy Garber   
Instructor(s): Arkadiy Garber   
* Demonstration of how FeGenie identifies iron-related proteins

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-4/README.md) | [Video presentation](https://www.youtube.com/watch?v=WV0GAGSD4kc) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/Arkadiy-Garber/bvcn-binder-FeGenie/master?urlpath=lab)  

Primary tools/programs used:
 * [FeGenie](https://github.com/Arkadiy-Garber/FeGenie)
    * [Citation](https://www.frontiersin.org/articles/10.3389/fmicb.2020.00037/full)

---

## Lesson 5 -- Targeted HMM-based annotation 
### Introductory material
Date posted: 9 May 2020   
Author(s): Arkadiy Garber   
Instructor(s): Arkadiy Garber   
* Introduction to HMM resources
* How to merge existing HMMs with MagicCave
* How to build custom HMMs

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-5/Lesson-5-Annotation-with-HMMs.pdf) | [Video presentation](https://www.youtube.com/watch?v=TUjxP_8d-MY)

### Interactive material
### Tutorial 1: MagicCave
Date posted: 9 May 2020   
Author(s): Arkadiy Garber   
Instructor(s): Arkadiy Garber   
* Demonstration of MagicCave for using existing HMM profiles

[Content](https://github.com/biovcnet/topic-functional-annotation/tree/master/Lesson-5#walkthrough) | [Video presentation](https://www.youtube.com/watch?v=zhvHgVkURwg) | [![Binder](https://mybinder.org/badge_logo.svg)](https://gesis.mybinder.org/binder/v2/gh/biovcnet/bvcn-binder-magiclamp/master?urlpath=lab)  

Primary tools/programs used:
 * [MagicCave](https://github.com/Arkadiy-Garber/MagicCave)

### Interactive material
### Tutorial 2: HMM development and calibration, HmmGenie
Date posted: 9 May 2020   
Author(s): Arkadiy Garber   
Instructor(s): Arkadiy Garber   
* Designing and calibrating custom HMM profiles

[Content](https://github.com/biovcnet/topic-functional-annotation/tree/master/Lesson-5#walkthrough-1) | [Video presentation](https://www.youtube.com/watch?v=LKX678JzRfU) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/biovcnet/bvcn-binder-hmmgenie/master?urlpath=lab)  

---

## Lesson 6 -- Kyoto Encyclopedia of Genes and Genomes - KEGG 
### Introductory material
Date posted: 23 May 2020   
Author(s): Arkadiy Garber and Dr. Ben Tully   
Instructor(s): Arkadiy Garber and Dr. Ben Tully   
* Introduction and interpreting KEGG pathways
* Annotating proteins using BLASTKOALA, GHOSTKOALA, and KOFAMKOALA
* Description of KEGG-Decoder

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-6/Lesson-6-Annotation-with-KEGG.pdf) | [Video presentation](https://youtu.be/1v4UzjE7K2g)

### Interactive material
### Tutorial: KEGG-Decoder
Date posted: 23 May 2020   
Author(s): Arkadiy Garber and Dr. Ben Tully   
Instructor(s): Dr. Ben Tully   
* Demonstration of KEGG-Decoder

[Content](https://github.com/biovcnet/topic-functional-annotation/tree/master/Lesson-6) | [Video presentation](https://youtu.be/fdqVTmvT3j4) | [![Binder](https://mybinder.org/badge_logo.svg)](https://gesis.mybinder.org/binder/v2/gh/biovcnet/bvcn-binder-kegg-koala/master?urlpath=lab)  

Primary tools/programs used:
 * [KEGG-Decoder](https://github.com/bjtully/BioData/tree/master/KEGGDecoder)

---

## Lesson 7 -- Predicting Secondary Metabolites with AntiSMASH 
### Introductory material
Date posted: 4 August 2020   
Author(s): Arkadiy Garber   
Instructor(s): Arkadiy Garber   
* Introduction to Secondary Metabolites
* Antimicrobials
* Siderophores
* Introduction to AntiSMASH
* Overview of AntiSMASH web interface

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-7/Lesson-7-AntiSMASH.pdf) | [Video presentation](https://youtu.be/GMIFF81Or4E)

### Interactive material
### Tutorial: AntiSMASH
Date posted: 4 August 2020   
Author(s): Arkadiy Garber   
Instructor(s): Arkadiy Garber   
* Demonstration of how to use standalone command-line AntiSMASH

[Content](https://github.com/biovcnet/topic-functional-annotation/blob/master/Lesson-7/README.md) | [Video presentation](https://youtu.be/seiPm8-Of7c) | [![Binder](https://mybinder.org/badge_logo.svg)](https://gesis.mybinder.org/binder/v2/gh/biovcnet/bvcn-binder-antismash/master?urlpath=lab)  

Primary tools/programs used:
 * [AntiSMASH](https://antismash.secondarymetabolites.org/#!/about)
   * [Citation](https://doi.org/10.1093/nar/gkz310)
 * [Mike Lee's bioin_tools](https://github.com/AstrobioMike/bioinf_tools)

---

## Lesson 8 -- Pseudogene prediction using Pseudo-Finder 
### Introductory material
Date posted: 22 October 2020   
Author(s): Arkadiy Garber   
Instructor(s): Arkadiy Garber   
* What are pseudogenes?
* How do you detect pseudogenes?
* Introduction to Pseudo-Finder
* Example for determining pseudogene prevalence

[Content]() | [Video presentation](https://youtu.be/h8sko_KEnD4)

### Interactive material
### Tutorial: Pseudo-Finder
Date posted: 22 October 2020   
Author(s): Arkadiy Garber   
Instructor(s): Arkadiy Garber   
* Demonstration of how to use Pseudo-Finder

[Content](https://github.com/biovcnet/bvcn-binder-pseudofinder/blob/master/README.md) | [Video presentation](https://youtu.be/OWtdr6EqOYU) | [![Binder](https://mybinder.org/badge_logo.svg)](https://gesis.mybinder.org/binder/v2/gh/biovcnet/bvcn-binder-pseudofinder/master?urlpath=lab)  

Primary tools/programs used:
 * [Pseudo-Finder](https://github.com/filip-husnik/pseudofinder)
 
---


 # Extended Resources and Publications

* [Introduction to Braker2](https://bioinformaticsworkbook.org/dataAnalysis/GenomeAnnotation/Intro_to_Braker2.html)
* [MAKER Tutorial for WGS Assembly and Annotation](http://weatherby.genetics.utah.edu/MAKER/wiki/index.php/MAKER_Tutorial_for_WGS_Assembly_and_Annotation_Winter_School_2018#Ab_Initio_Gene_Prediction)