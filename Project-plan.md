## Project plan 

**Aim of the project**

The aim of the project is to identify what genes enables the bacteria _Enterococcus faecium_ to grow in human serum and to survive antibiotica.


**Analysis**

What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?

1. The Reads will be evaluated with FastQC.

2. A genome assymbly of the PacBio reads will be performed. The assmbly will be done using Canu. The assemblu will take approxemately 4.5 hours.

3. The assembly will be evaluated using QUAST. This will take about 15 minutes.

4. A structural and functional annotation will be performed. Prokka will be used, and it will take about 5 minutes.

5. A synteny comparison with a closely related genome wil be performed. I am not sure what method to use for this.

6. The reads are already trimmed. However, preprocessing will be done once for training. Trimmomatic will be used, and this will ttake approximately 50 min. The trimmed reads will be evaluated with FastQC again for comparison.

7. The RNA-Seq reads will be aligned against the assembled genome. BWA will be used for this.

8. A differential analysis between the rich-medium and the heat-inactivated serum conditions will be performed. Htseq will be used, and it will take about 2-7 h. Then, DESeq2 will be used for finding relevant genes.




**Time frame**

The first checkpoint is 15/4 and includes genome assembly and genom annotation. This means that step 1-3 will be done by 15/4. THe next checkpoint is 28/4 and includes comparative genomics. This means that step 4 should be done by this checkpoint. The next checkpoint is 4/5. This chekpoint includes RNA-mapping. This means that step 5-6 will be done by 4/5.

|Lab|What to do|
|---|---|
|16/4|Project plan|
|9/4|Gene assembly, step 2|
|14/4|Assembly evaluation, annotation and synteny search. Step 3-4|
|15/4|Checkpoint 1. Meeting with Linnea|
|20/4|Start with step 6|
|23/4||
|28/4|Checkpoint 2. Step 5 should be done.|
|29/4||
|3/5||
|4/5|Checkpoint 3. step 7 should be done|
|11/5||
|17/5||
|19/5||


**Data types**

In this project I will handle data from both genome sequencing and RNA-seq reads. Illumina, PacBio and Nanopore ave been used to generate these sequences. I will not store the raw data in my directory. Instead i will make a soft link to the raw data in my directory. The files generated from the analysis will be stored on my directory.


**Data organization**

The project will have 3 folders: raw_data, code, and analyses. The raw_code folder will contain all raw data through a soft link. The code folder will contain all code used in this project. Apart from the bash scripts, a README file will be added. This file will contain all commandos that are done that are not included in the scripts. The analyses folder will contain one folder for ach analysis done. They will be numbered in the order the were done. The corresponding script to each analysis in the code folder will be numbered accordingly.

**Hypothesis**

Similair results as the article:

- This analysis revealed that 27.8% of geneson the E. faecium E745 genome were differentially expressed in these two conditions.
- A gene cluster with a role in purine biosynthesis was among the most upregulated genes in E. faecium E745 upon growth in serum
- Genes involved in de novo nucleotide biosynthesis (including pyrK_2, pyrF, purD, purH)
- a gene encoding a phosphotransferase system subunit (manY_2)





