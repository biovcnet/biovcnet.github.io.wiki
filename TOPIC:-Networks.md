**Code associated will all lessons can be found on the [github page](https://github.com/biovcnet/NetworkScienceIntroduction)**

## Suggested prerequisites for this topic

* [Some familiarity with R](https://github.com/biovcnet/biovcnet.github.io/wiki/TOPIC%3A-R)
* For Lesson 1 - a familiarity with 16S rRNA gene amplicon datasets (Not Required for Lessons 2+)

# Overview

* **[Lesson 1](#lesson-1----building-a-network-from-abundance-data)**: Building a network from abundance data
* **[Lesson 2](#lesson-2----visualizing-your-network)**: Visualizing Your Network
* **[Lesson 3](#lesson-3----analyzing-your-network)**: Analyzing Your Network

# Lessons
## Lesson 1 -- Building a network from abundance data
### Lesson 1.1: Correlation Networks and Compositional Data
Date posted: 09 April 2020  
Author(s): Dr. Jacob A. Cram  
Instructor(s): Dr. Joy Buongiorno, Dr. Jacob A. Cram, Dr. Jake L. Weissman

 * Building a correlation network from amplicon data
 * Dealing with compositional data
 * Centered log-ratio transform
 * SparCC

[Content](https://biovcnet.github.io/_pages/NetworkScience_SparCC.nb) | [Video presentation](https://www.youtube.com/watch?v=flOeJn0_JSE&t=85s)

Primary tools/programs used:

- [SparCC](https://doi.org/10.1371/journal.pcbi.1002687) (implemented in [SpiecEasi]())
- [The compositionality problem](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004075) inherent in [microbiome data](https://www.frontiersin.org/articles/10.3389/fmicb.2017.02224/full?report=reader)

### Lesson 1.2: The Graphical Lasso
Date posted: 16 April 2020  
Author(s): Dr. Jake L. Weissman  
Instructor(s): Dr. Joy Buongiorno, Dr. Jacob A. Cram, Dr. Jake L. Weissman

 * Issues with correlation networks
 * The graphical lasso
 * SpiecEasi

[Content](https://biovcnet.github.io/_pages/NetworkScience_glasso) | [Video presentation](https://youtu.be/40I9pLlu0LA)

Primary tools/programs used:

- ["Sparse and Compositionally Robust Inference of Microbial Ecological Networks"](https://doi.org/10.1371/journal.pcbi.1004226)

### Lesson 1.3: Building Time-Lagged Networks (From Time-Series Data)
Date posted: 09 April 2020  
Author(s): Dr. Jacob A. Cram  
Instructor(s): Dr. Jacob A. Cram 

* Building time-lagged networks in R (no LSA/eLSA needed)
* Correcting for compositionality with SparCC when building time-lagged networks

[Content](https://biovcnet.github.io/_pages/NetworkScience_timelag.nb) | [Video presentation](https://youtu.be/ZzSU2VDBGAc)

Primary tools/programs used:

- [SparCC](https://doi.org/10.1371/journal.pcbi.1002687)
- [igraph](https://igraph.org/r/)

### Lesson 1.4: Extended Local Similarity Analysis Method for Time-Series
Date posted: 6 June 2020  
Author(s): Dr. Jacob A. Cram  
Instructor(s): Dr. Jacob A. Cram 

* Building time-lagged networks with eLSA

[Video presentation](https://youtu.be/inCIU0deMoU)

Primary tools/programs used:

* [eLSA](https://bitbucket.org/charade/elsa/wiki/Home)
    * [Citation](https://bmcsystbiol.biomedcentral.com/articles/10.1186/1752-0509-5-S2-S15)


---

## Lesson 2 -- Visualizing Your Network

### Lesson 2.1: Visualization With Cytoscape
Date posted: 23 April 2020  
Author(s): Dr. Joy Buongiorno  
Instructor(s): Dr. Joy Buongiorno, Dr. Jacob A. Cram, Dr. Jake L. Weissman

 * A tour of cytoscape's visualization capabilities

[Content](https://github.com/biovcnet/NetworkScienceIntroduction/blob/master/Cytoscape_tute.txt) | [Video presentation](https://youtu.be/f67jKjOZJaQ)

Primary tools/programs used:

- [Cytoscape](https://cytoscape.org/)

### Lesson 2.2: Visualization in R With igraph
Date posted: 30 April 2020  
Author(s): Dr. Jake L. Weissman  
Instructor(s): Dr. Joy Buongiorno, Dr. Jacob A. Cram, Dr. Jake L. Weissman

 * A tour of igraph's visualization capabilities

[Content](https://biovcnet.github.io/_pages/NetworkScience_igraphviz) | [Video presentation](https://youtu.be/o81EAeW5yuU)

Primary tools/programs used:
- [igraph](https://igraph.org/r/)

## Lesson 3 -- Analyzing Your Network

### Lesson 3.1: Clustering with igraph
Date posted: 07 May 2020  
Author(s): Dr. Joy Buongiorno  
Instructor(s): Dr. Joy Buongiorno, Dr. Jacob A. Cram, Dr. Jake L. Weissman

 * An introduction to network clustering with the igraph package in R

[Content](https://biovcnet.github.io/_pages/NetworkScience_igraphcluster) | [Video presentation](https://www.youtube.com/watch?v=cs27VeTzrtU&feature=youtu.be)

Primary tools/programs used:  
- [igraph](https://igraph.org/r/)

### Lesson 3.2: Random Network Models
Date posted: 22 May 2020  
Author(s): Dr. Jake L. Weissman  
Instructor(s): Dr. Joy Buongiorno, Dr. Jacob A. Cram, Dr. Jake L. Weissman

 * An introduction to random network models
 * Degree distributions
 * Erdos-Reyni Networks
 * Barabasi-Albert Algorithm
 * Stochastic Block Models

[Content](https://biovcnet.github.io/_pages/NetworkScience_randomnetworks) | [Video presentation](https://www.youtube.com/watch?v=7awE4UfHWoo)

Primary tools/programs used:  
- [igraph](https://igraph.org/r/)
- [randnet](https://cran.r-project.org/web/packages/randnet/index.html)

# Extended Resources and Publications
* Course: [Understanding and Exploring Network Epidemiology in the Time of Coronavirus](http://www.combine.umd.edu/network-epidemiology/)
* Textbook (free):[Network Science by Barabasi](http://networksciencebook.com/)
* Textbook (not free but very popular): [Networks by Newman](https://global.oup.com/academic/product/networks-9780198805090?cc=us&lang=en&)
* [List of Netsci Tools](https://www.combine.umd.edu/network-science-tool-resources/)
* Course Website (UMD grad course): [Networks Across Scales](http://www.hcbravo.org/networks-across-scales/)
* [Netsci Readings (somewhat more advanced)](https://wiki.santafe.edu/index.php/Background_Readings_CSSS19#Networks)
* Tool: [Robust Regression with Compositional Covariates](https://arxiv.org/abs/1909.04990) (may be useful for building networks with non-compositional covariates such as environmental measurements)
* [Power-law distributions in empirical data](https://arxiv.org/abs/0706.1062) and [companion page](http://tuvalu.santafe.edu/~aaronc/powerlaws/)
* SFI Introductory Course on Networks: [Complexity Explorer](https://www.complexityexplorer.org/courses/104-introduction-to-complexity)
* SFI Graduate Course on NetSci: [CSCI 5352](http://tuvalu.santafe.edu/~aaronc/courses/5352/)
