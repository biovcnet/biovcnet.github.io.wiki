# Networks
## Suggested prerequisites for this topic

* Basic R competence (ability to install a package, execute example code)
* For Lesson 1&2, a basic familiarity with 16s amplicon data (not necessary for lessons 3+)

# Overview

This topic will cover:
* Building co-occurrence networks from abundance data (e.g., amplicon data)
* Basic network visualization and analysis, both in a GUI (e.g., cytoscape) and in R
* Advanced topics in network analysis (based on student interest)

# Lessons

See the course [github repository](https://github.com/biovcnet/NetworkScienceIntroduction) for all code and tutorials used in the video lessons.

---

# Lesson 1 -- Building a network from abundance data

## Lesson 1.1: Correlation Networks and Compositional Data
Date posted: 11 April 2020  
Author(s): Dr. Jacob A. Cram  
Instructor(s): Dr. Joy Buongiorno, Dr. Jacob A. Cram, Dr. Jake L. Weissman

 * Building a correlation network from amplicon data
 * Dealing with compositional data
 * Centered log-ratio transform
 * SparCC

[Content](https://biovcnet.github.io/_pages/NetworkScience_glasso)| [Video presentation](https://youtu.be/40I9pLlu0LA)
Primary tools/programs used:
    - [SparCC](https://doi.org/10.1371/journal.pcbi.1002687) (implemented in [SpiecEasi]())
    - [The compositionality problem](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004075) inherent in [microbiome data](https://www.frontiersin.org/articles/10.3389/fmicb.2017.02224/full?report=reader)

## Lesson 1.2: The Graphical Lasso
Date posted: 11 April 2020  
Author(s): Dr. Jake L. Weissman  
Instructor(s): Dr. Joy Buongiorno, Dr. Jacob A. Cram, Dr. Jake L. Weissman

 * Issues with correlation networks
 * The graphical lasso
 * SpiecEasi

[Content](https://biovcnet.github.io/_pages/NetworkScience_glasso)| [Video presentation](https://youtu.be/40I9pLlu0LA)

---

# Lesson 2 -- Visualizing Your Network

## Lesson 2.1: Visualization With Cytoscape
Date posted: 11 April 2020  
Author(s): Dr. Joy Buongiorno  
Instructor(s): Dr. Joy Buongiorno, Dr. Jacob A. Cram, Dr. Jake L. Weissman

 * Building a correlation network from amplicon data
 * Dealing with compositional data
 * Centered log-ratio transform
 * SparCC

[Content](https://github.com/biovcnet/NetworkScienceIntroduction/blob/master/Cytoscape_tute.txt)| [Video presentation](https://youtu.be/f67jKjOZJaQ)

## Lesson 2.2: Visualization in R With igraph
Date posted: 11 April 2020  
Author(s): Dr. Jake L. Weissman  
Instructor(s): Dr. Joy Buongiorno, Dr. Jacob A. Cram, Dr. Jake L. Weissman

 * Building a correlation network from amplicon data
 * Dealing with compositional data
 * Centered log-ratio transform
 * SparCC

[Content](https://biovcnet.github.io/_pages/NetworkScience_igraphviz)| [Video presentation](https://youtu.be/o81EAeW5yuU)



Midway through the introductory set of lessons we will poll students to gauge interest in special topics classes. These may include:
* **clustering**
* **visualizing big networks**
* label propagation (predicting features/quantities on nodes using network structure)
* **time series data**
* random network models (e.g., barabasi-albert, erdos-reyni)
* link prediction (inferring missing edges, adding new nodes, etc.)
* bipartite networks

# Tools
* Lesson 1
    * [SparCC](https://doi.org/10.1371/journal.pcbi.1002687) (implemented in [SpiecEasi]())
    * [The compositionality problem](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004075) inherent in [microbiome data](https://www.frontiersin.org/articles/10.3389/fmicb.2017.02224/full?report=reader)

* Lesson 2
    * [SpiecEasi](https://github.com/zdk123/SpiecEasi)
        - ["Sparse and Compositionally Robust Inference of Microbial Ecological Networks"](https://doi.org/10.1371/journal.pcbi.1004226)

* Lesson 3
    * [Cytoscape](https://cytoscape.org/)

* Lesson 4
    * [igraph](https://igraph.org/r/)

# Extended Resources and Publications
* Course: [Understanding and Exploring Network Epidemiology in the Time of Coronavirus](http://www.combine.umd.edu/network-epidemiology/)
* Textbook (free):[Network Science by Barabasi](http://networksciencebook.com/)
* Textbook (not free but very popular): [Networks by Newman](https://global.oup.com/academic/product/networks-9780198805090?cc=us&lang=en&)
* [List of Netsci Tools](https://www.combine.umd.edu/network-science-tool-resources/)
* Course Website (UMD grad course): [Networks Across Scales](http://www.hcbravo.org/networks-across-scales/)
* [Netsci Readings (somewhat more advanced)](https://wiki.santafe.edu/index.php/Background_Readings_CSSS19#Networks)
* Tool: [Robust Regression with Compositional Covariates](https://arxiv.org/abs/1909.04990) (may be useful for building networks with non-compositional covariates such as environmental measurements)
