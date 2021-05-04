The quality of the provided reads where evaluated using FastQC. The paired reads where evaluated together.

**What is the structure of a FASTQ file?**

The FASTQ file format is textbased. It contains nucleotide sequences, and the corresponding quality scores. There is usaully 4 lines per sequence. The first line has a identifier, similait to a FASTA tiltle line. The seciónd line contains the sequnce letters. The third line start with "+" and can optionally contain the sequence identifier. The fourth line contains the quality of the sequence.

**How is the quality of the data stored in the FASTQ files? How are paired reads identified?**

The quality of the reads are represented in the fourth line with ASCII characters. The characters represent numerical scores.

**How is the quality of your data?**

The quality of my data is good. The quality scores for the bases quality scores were above 30 according to the FastQC analysis. This is probably because all reads were already trimmed.

**What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**

I did not find any issues.
