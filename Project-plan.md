## Project plan (Not done!)

**Aim of the project**

The aim of the project is to identify what genes enables the bacteria _Enterococcus faecium_ to grow in human serum and to survive antibiotica.

**Analysis**

What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?

1. A genome assymbly of the PacBio reads will be performed. The assmbly will be done using Canu. The assemblu will take approxemately 4.5 hours.

2. The assembly will be evaluated using QUAST. This will take about 15 minutes.

3. A structural and functional annotation will be performed. Prokka will be used, and it will take about 5 minutes.

4. A synteny comparison with a closely related genome wil be performed. I am not sure what method to use for this.

5. The reads are already trimmed. However, preprocessing will be done once for training. Trimmomatic will be used, and this will ttake approximately 50 min.

6. The RNA-Seq reads will be aligned against the assembled genome. BWA will be used for this.

7. A differential analysis between the rich-medium and the heat-inactivated serum conditions will be performed. Htseq will be used, and it will take about 2-7 h.

