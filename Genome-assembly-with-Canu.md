To assembly the genome, canu was used.

**What information can you get from the plots and reports given by the assembler (if
you get any)?**

The report file contains the analysis made dureng the assembly. This includes histograms of the lenghts of the reads, the k-mers in the raw reads and the corrected reads. The file also includes summaries of corrected data, overlaps and contig legths.

**What intermediate steps generate informative output about the assembly?**

**How many contigs do you expect? How many do you obtain?**

The best case scenario would be to only have 7 contigs, since there is 1 chromosome and 6 plasmids in the bacteria according to the article. I obtained 9 contigs, wich is close. The largest contig I reveived was 2 775 628 bp in legth wich is close to length of the chromosome according to the article (2 7 65 010 bp). It was alos circular wich further imply that this contig represent the chromosome. Three of the other 7 contigs where also suggested to be circular, wich imply that these are plasmids. The last 4 contigs are not suggested to be circular, and are probably a incomplete plasmids.

**What is the difference between a ‘contig’ and a ‘unitig’?**

A contig is a set of reads that together contigoiusly span over an interval. An untig is a type of contig where there are no no competing choices in terms of internal overlaps. (1)

**What is the difference between a ‘contig’ and a ‘scaffold’?**

A scaffold consists of several contigs that are separated by gaps of known lenght. (1)

**What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**

A k-mer is a substring in a sequence of leght k. Canu wights k-mers based on their repetiveness. The k-mers are used in the assembly to connect the reads in order to create contigs. A short k-mer increases the computation time.

- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
- How different do different assemblers perform for the same data?
- Can you see any other letter appart from AGTC in your assembly? If so, what are
those?