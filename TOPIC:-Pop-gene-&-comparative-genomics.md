## Suggested prerequisites for this topic
* [A working Unix environment](https://github.com/biovcnet/biovcnet.github.io/wiki/1.-Setting-up-a-local-Linux-(or-Unix)-environment) (though practice environments are available for lessons below)
* [Experience with the command line](https://github.com/biovcnet/biovcnet.github.io/wiki/TOPIC%3A-Unix)

# Overview

* **[Lesson 1](#lesson-1-----comparative-genomics-using-dnds)**: Comparative Genomics using dN/dS
* **[Lesson 2](#lesson-2-----An-Extremely-Brief-Introduction-to-the-McDonald-Kreitman-Test-for-Selection)**: An Extremely Brief Introduction to the McDonald-Kreitman Test for Selection
* **[Lesson 3](#lesson-3----phylogenetically-structured-data)**: Phylogenetically-structured Data

# Lessons
## Lesson 1 --  Comparative Genomics using dN/dS
### Introductory material
Date posted:  12 May 2020  
Author(s):  Arkadiy Garber  
Instructor(s):  Arkadiy Garber and Dr. Jake L. Weissman
* Synonymous vs. nonsynonymous mutations:
   * Estimating selection using dN/dS
   * Limitations of dN/dS

[Content](https://github.com/biovcnet/topic-pop-gen-and-comparative-genomics/tree/master/Lesson-1) | [Video presentation](https://www.youtube.com/watch?v=NtFuHFp0xB4)

### Interactive material
Date posted:  12 May 2020  
Author(s):  Arkadiy Garber  
Instructor(s):  Arkadiy Garber

* Introduction to PAML
   * PAML programs
   * Input and output files
   * Making a codon alignment
   * The codeml.ctl file
   * Running codeml

[Content](https://github.com/biovcnet/topic-pop-gen-and-comparative-genomics/tree/master/Lesson-1) | [Video presentation](https://www.youtube.com/watch?v=stjJHfQ51sA) | [![Binder](https://mybinder.org/badge_logo.svg)](https://gesis.mybinder.org/binder/v2/gh/biovcnet/bvcn-binder-paml/master?urlpath=lab)

Primary tools/programs used:
* [PAML](http://abacus.gene.ucl.ac.uk/software/paml.html) 
    

---

## Lesson 2 --  An Extremely Brief Introduction to the McDonald-Kreitman Test for Selection
### Introductory material
Date posted:  20 May 2020  
Author(s):  Dr. Jake L. Weissman  
Instructor(s):  Dr. Jake L. Weissman  and Arkadiy Garber
* Why the MK-Test?
* Intuition behind the test
* Running the test on a large set of genes from Listeria monocytogenes

[Slides](https://github.com/biovcnet/topic-pop-gen-and-comparative-genomics/blob/master/Lesson-2/TeX/lesson-mkt.pdf) | [Tutorial](https://biovcnet.github.io/_pages/lesson-mktest) | [Video presentation](https://www.youtube.com/watch?v=73hhXirGP3k)

---

## Lesson 3 -- Phylogenetically Structured Data
### Introduction and demonstraion
Date posted:  13 July 2020  
Author(s):  Dr. Jake L. Weissman  
Instructor(s):  Dr. Jake L. Weissman

* Between-species comparative studies
* Dealing with phylogenetic structure (detecting phylogenetic signal in traits, correcting for it with PGLS)

[Slides](https://github.com/biovcnet/topic-pop-gen-and-comparative-genomics/blob/master/Lesson-3/lesson-phylogenetically-structured-data_slides.pdf) | [Tutorial](https://biovcnet.github.io/_pages/lesson-phylogenetically-structured-data) | [Video presentation](https://youtu.be/Y2tHcELmhUM)

---

# Extended resources and publications

### Pop Gen In R
* Lots of tutorials, especially for SNP data: [Population Genetics in R](https://popgen.nescent.org/index.html)
* Again, another set of intro tutorials that look nice: [Population genetics and genomics in R](https://grunwaldlab.github.io/Population_Genetics_in_R/index.html)
* [pegas](https://www.ncbi.nlm.nih.gov/pubmed/20080509)
* [popgenome]()
* For the MK test: [iMKT](https://imkt.uab.cat/rpackage.html)

### Useful Papers
* [Practical Approaches for Detecting Selection in Microbial Genomes](https://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1004739&type=printable)

### Textbooks/Lecture Notes
* Free: [Population and Quantitative Genetics by Graham Coop](https://github.com/cooplab/popgen-notes)
* Not Free (but very good, instructor's pick): [Molecular Population Genetics by Matt Hahn](https://global.oup.com/academic/product/molecular-population-genetics-9780878939657?cc=us&lang=en&)

*(there are many good/short popgen textbooks, e.g., [by Gillespie](https://www.amazon.com/Population-Genetics-John-H-Gillespie/dp/0801880092), the two above are just two good ones with a nice focus on practical considerations)*