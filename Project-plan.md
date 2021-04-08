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

6. 


● What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyze the data?

● What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)

● How will you organize your data? (see “Project Organization”)