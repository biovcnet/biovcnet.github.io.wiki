# Prerequisites

* Basic R competence (ability to install a package, execute example code)
* For Lesson 1&2, a basic familiarity with 16s amplicon data (not necessary for lessons 3+)

# Overview

This topic will cover:
* Building co-occurrence networks from abundance data (e.g., amplicon data)
* Basic network visualization and analysis, both in a GUI (e.g., cytoscape) and in R
* Advanced topics in network analysis (based on student interest)

# Lessons

See the course [github repository](https://github.com/biovcnet/NetworkScienceIntroduction) for all code and tutorials used in the video lessons.

1. Building a network from abundance data: Part 1 ([Video](https://www.youtube.com/watch?v=flOeJn0_JSE), [Tutorial](https://biovcnet.github.io/_pages/NetworkScience_SparCC.nb))
    - Correlation and corrections for compositional data (Spearman rho, CLR, and SparCC)
2. Building a network from abundance data: Part 2 ([Video](https://youtu.be/40I9pLlu0LA), [Tutorial](https://biovcnet.github.io/_pages/NetworkScience_glasso))
    - The graphical lasso, spieceasi
3. Visualizing and Analyzing at your network with a GUI ([Video](https://youtu.be/f67jKjOZJaQ), [Tutorial](https://github.com/biovcnet/NetworkScienceIntroduction/blob/master/Cytoscape_tute.txt))
    - Cytoscape
5. Basic Network Visualization in R  ([Video](https://youtu.be/o81EAeW5yuU), [Tutorial](https://biovcnet.github.io/_pages/NetworkScience_igraphviz))
    - A tour of igraph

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
