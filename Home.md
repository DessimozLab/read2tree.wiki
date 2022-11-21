


**Welcome to the read2tree wiki!**

&nbsp;


Read2Tree is a package to infer Multiple Sequence Alignment which could be used to infer thee species tree. The input of R2T is either DNA or RNA sequencing reads. 


You can see how different Read2Tree is compared to the standard pipeline of species tree inference in the following figure.

&nbsp;

[[https://raw.githubusercontent.com/DessimozLab/read2tree/main/archive/wiki_images/figure1.jpg|width=700px]]  

&nbsp;

This wiki contains useful information for the read2tree package. Let's get started !

To run read2tree two things are required as input:

1- The DNA sequencing reads as FASTQ file(s).
2- A set of reference orthologous groups, i.e. marker genes.

In the page [How to obtain marker genes?](https://github.com/DessimozLab/read2tree/wiki/obtaining-marker-genes/) we describe how to obtain the latter using OMA browser.

You need to know which argument to use with Read2Tree, which could be found here [The details of arguments](https://github.com/DessimozLab/read2tree/wiki/Details-of-arguments/). For example for your short or long read sequencing data, we use either NGM or NGMLR package as the read aligner. 

Once you finish the run, you could the  output log of yours with the [expected output log](https://github.com/DessimozLab/read2tree/wiki/Expected-output-log-for-the-test-example).


Besides, you could check the intermediate files, the  [description of output files](https://github.com/DessimozLab/read2tree/wiki/output-files/). This is based on the following figure showing how it works.

[[https://raw.githubusercontent.com/DessimozLab/read2tree/main/archive/wiki_images/figure_1sp.jpg|width=700px]]  
&nbsp;


If you want to reproduce the results of the Read2Paper, you may check [here](https://github.com/dvdylus/read2tree_paper/tree/main). 
Specifically, for covid analysis, check out this [instruction](https://github.com/dvdylus/read2tree_paper/blob/main/corona/README.md).

We were able to infer the phylogeny for 10,283 covid species within reasonable computation time. 

[[https://raw.githubusercontent.com/DessimozLab/read2tree/main/archive/wiki_images/covid1.jpg|width=300px]]  
[[https://raw.githubusercontent.com/DessimozLab/read2tree/main/archive/wiki_images/covid2.jpg|width=400px]]  



And the final remark is that we actively help users to set up their system to use Read2Tree. Feel free to create a new issue [here](https://github.com/DessimozLab/read2tree/issues) or contact us by email.


Thanks for using Read2Tree and hope you enjoyed it !
Chao! 



