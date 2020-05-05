# R
## Suggested prerequisites for this topic

* Access to R, lessons will be taught through [RStudio Cloud](https://rstudio.cloud/)
* (_Optional_) [Command line experience](https://github.com/biovcnet/biovcnet.github.io/wiki/2.-Using-the-Command-line)

# Overview

* the fundamentals of coding in the R language
* methods for importing data to R and data wrangling
* methods for data analysis
* troubleshooting your own R code
* how to generate graphs or figures in R
* the use of R in the context of analyzing commonly encountered data types (e.g., amplicon sequence results, differential expression, etc.)

# Lessons

All lesson materials can be found at the [BVCN GitHub repo for R](https://github.com/biovcnet/topic-R). Code can be directly run in RStudio Cloud with access to the BVCN RStudio Cloud workspace (_ask for access_).  

---

# Lesson 1 -- Introduction to R & access to RStudio Cloud

## Lesson 1.1: Getting Started
Date posted: 06 April 2020  
Author(s): Dr. Sarah Hu, Dr. Liz Suter, Dr. Alexis Marshall  
Instructor(s): Dr. Sarah Hu, Dr. Liz Suter, Dr. Alexis Marshall  

 * Understand RStudio working environment
 * Basic syntax in R
 * Assigning a variable

[Content](https://github.com/biovcnet/topic-R/blob/master/Lesson-1/Lesson01.R) | [Video presentation](https://www.youtube.com/watch?v=kicRl5UNE64&list=PL4K-daRUS2A9noShSQjLfFGnaXg7YelrO&index=1)

## Lesson 1.2: Hands-on Tutorial
Date posted: 08 April 2020  
Author(s): Dr. Sarah Hu, Dr. Liz Suter, Dr. Alexis Marshall  
Instructor(s): Dr. Sarah Hu, Dr. Liz Suter, Dr. Alexis Marshall  

[Content](https://github.com/biovcnet/topic-R/blob/master/Lesson-1/Lesson01.R) | [Video presentation](https://www.youtube.com/watch?v=u6vgWyD351g&list=PL4K-daRUS2A9noShSQjLfFGnaXg7YelrO&index=2)

---

# Lesson 2 -- Dealing with data frames

## Lesson 2.1: Getting Started
Date posted: 11 April 2020  
Author(s): Dr. Ella Sieradzki  
Instructor(s): Dr. Ella Sieradzki  

* Basic data table manipulation
* Import test data into R from .csv format
* Applying basic functions to a data table

[Content](https://github.com/biovcnet/topic-R/blob/master/Lesson-2/R-lesson02.R) | [Video presentation](https://www.youtube.com/watch?v=qWjo_o9QJBI&list=PL4K-daRUS2A9noShSQjLfFGnaXg7YelrO&index=3) 

## Lesson 2.2: Hands-on Tutorial
Date posted: 20 April 2020  
Author(s): Dr. Ella Sieradzki  
Instructor(s): Dr. Ella Sieradzki  

[Content](https://github.com/biovcnet/topic-R/blob/master/Lesson-2/R-lesson02.R) | [Video presentation](https://www.youtube.com/watch?v=_rep0HhPA-Y&list=PL4K-daRUS2A9noShSQjLfFGnaXg7YelrO&index=4) 

---

# Lesson 3 -- Introduction to Tidyverse

## Lesson 3.1: Getting Started
Date posted: 22 April 2020  
Author(s): Dr. Sarah Hu  
Instructor(s): Dr. Sarah Hu  

* Overview of data frames, matrices, and tibbles
* Showing how to work with data tables in base R vs. Tidyverse

[Content](https://github.com/biovcnet/topic-R/tree/master/Lesson-3) | [Video presentation](https://www.youtube.com/watch?v=Oj0yRXrvm2Q&list=PL4K-daRUS2A9noShSQjLfFGnaXg7YelrO&index=6) 

## Lesson 3.2: Hands-on Tutorial
Date posted: 22 April 2020  
Author(s): Dr. Sarah Hu  
Instructor(s): Dr. Sarah Hu   

[Content](https://github.com/biovcnet/topic-R/tree/master/Lesson-3) | [Video presentation](https://www.youtube.com/watch?v=_VVdPsnTrO4&list=PL4K-daRUS2A9noShSQjLfFGnaXg7YelrO&index=7) 

# Extended Resources and Publications
* R cheatsheets for [data visualization](https://www.google.com/url?q=https://rstudio.com/wp-content/uploads/2015/03/ggplot2-cheatsheet.pdf&sa=D&ust=1586210523941000&usg=AFQjCNFv7y_P5S9rW8LKJceigwgvmnqiAQ) and [data wrangling](https://rstudio.com/wp-content/uploads/2015/02/data-wrangling-cheatsheet.pdf)
* [Riffomonas](http://www.riffomonas.org/minimalR/) from Pat Schloss's group
* [R for data science](https://r4ds.had.co.nz/introduction.html)
* From [Happy Belly Bioinformatics](https://astrobiomike.github.io/):
  * [R Introduction](https://astrobiomike.github.io/R/basics)
  * [Indexing in R](https://astrobiomike.github.io/R/more_indexing)
  * [Some ways of analyzing an amplicon dataset with R](https://astrobiomike.github.io/amplicon/dada2_workflow_ex#analysis-in-r)
* [List of keyboard shortcuts, Windows and Mac](https://support.rstudio.com/hc/en-us/articles/200711853-Keyboard-Shortcuts)


### List of shortcut commands reviewed
* Execute command in R: (Mac) COMMAND+ENTER and (PC) CONTROL+ENTER
* Comment (```#```) or uncomment whole line: (Mac) COMMAND+SHIFT+C and (PC) CONTROL+SHIFT+C 
* Insert ```->``` operator: (Mac) OPTION+- and (PC) ALT+-

### List of questions addressed during **R Office hours**

* When you do cbind does it make it a dataframe and if not what is the difference between dataframes and cbinding?   
**Answer**: cbind() makes a matrix, while data.frame() makes a dataframe, otherwise they behave very similarly. To add, if you cbind() numeric and character type columns, it will make everything a character (because matrices require all contents are the same data type.
     * _Compare data frames and matrices_: Data frames and matrices are similar, but have some key differences. Matrices are basically a grid of things, those could be numbers or character strings. Data frames are technically lists, so each column can be a column of different data "types". Meaning, one column of a dataframe could be words (Factors) and other numbers.
* For index locations in lists or matrices, the first item is index 1, is this correct? (vs. python with 0 indexing) **Answer**: yes!
