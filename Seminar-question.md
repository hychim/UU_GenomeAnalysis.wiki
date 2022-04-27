# Practical information About Software
I skip the **Binning**, **Binning Evaluation**, **Homology Search**, **Phylogenetic placement** and some questions that are not related to this project.

## Read quality control
**What is the structure of a FASTQ file?**
```
@SEQ_ID
GATTTGGGGTTCAAAGCAGTATCGATCAAATAGTAAATCCATTTGTTCAACTCACAGTTT
+
!''*((((***+))%%%++)(%%%%).1***-+*''))**55CCF>>>>>>CCCCCCC65
```
- Here is a very simple example of a FASTQ file. A FASTQ file normally contains 4 lines for each sequence. 
   - The first line begins with a @ sign and followed with the sequence description.
   - The second line is the raw nucleotide sequence.
   - The third line normally is only a + sign and sometimes is followed with sequence description.
   - The forth line encodes the quality value(in ASCII format) for the sequence for each nucleotide. 

**How is the quality of the data stored in the FASTQ files? How are paired reads identified?**
- The FASTQ files quality is encoded with ASCII instead of actual quality numbers.
- The paired reads can be identified in the first line in the FASTQ file. In our case, if it is ended with .1, that's means it is forward read and if it is .2 that means it is reverse reads. For example, SRR6040095.60157860.1 is a forward reads and its reverse reads should be SRR6040095.60157860.2 (same headers in the same order in the another FASTQ file).

**How is the quality of your data?**
- Based on the result in FastQC, we can see that the quality of the data is not good.
- We can also view the quality directly where the quality are mostly captial letter instead of symbol which is also good.
- However, in most sequence, the quality in two ends are low.

**What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**
- blalalalalal, low quality in 2 ends due to the Illumina machine?
- We can solve that by trimming which can trimmed low quality sequence and adapter off.

## Reads preprocessing
**How many reads have been discarded after trimming?**
- *Input Read Pairs: 1494547 Both Surviving: 1493963 (99.96%) Forward Only Surviving: 77 (0.01%) Reverse Only Surviving: 496 (0.03%) Dropped: 11 (0.00%)* -> LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
- *Input Read Pairs: 1494547 Both Surviving: 1430486 (95.71%) Forward Only Surviving: 18555 (1.24%) Reverse Only Surviving: 38677 (2.59%) Dropped: 6829 (0.46%)* ->LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:50

**How can this affect your future analyses and results?**
- Higher quality of reads can form higher quality genome assembly.

**How is the quality of your data after trimming?**
- The average quality is higher now. Reads that have low quality have been trimmed.

**What do the LEADING, TRAILING and SLIDINGWINDOW options do?**
- LEADING:3          -> remove bases with quality below 3 started from 5’ end
- TRAILING:3         -> remove bases with quality below 3 started from 3’ end 
- SLIDINGWINDOW:4:15 -> set the size of sliding window to 4, and cutoff when average quality below 15
- MINLEN:36          -> discards reads that are shorter than 36bp after cutoff


## Genome and Metagenome Assembly
**What information can you get from the plots and reports given by the assembler (if you get any)?**
- According to CANU’s documentation, it will report the histogram of read lengths, the histogram or k-mer in the raw and corrected reads, the summary of corrected data, summary of overlaps, and the summary of contig lengths.

**What intermediate steps generate informative output about the assembly?**
- There are 3 phases: correction, trimming and assembly. In correction and trimming phase, reads quality improved, can see report or histogram of reads and mers of each step. The assembly phase will order the reads into contigs, generate consensus sequences and create graphs of alternate paths, also provide reports and histograms.

**How many contigs do you expect? How many do you obtain?**
- Found, in version 2, after consensus generation:
   - contigs:      651 sequences, total length 30837992 bp (including 35 repeats of total length 562509 bp).
   - bubbles:      85 sequences, total length 1707103 bp.
   - unassembled:  6574 sequences, total length 43122408 bp.
- I get 651 contigs but in the NCBI scaffold 11 result, there is only one contigs. (I don't know why they can get only one contigs)

**What is the difference between a ‘contig’ and a ‘unitig’?**
- contig -> A maximal set of reads in a layout which in aggregate cover a contiguous interval.
- unitig -> A uniquely assembleable subset of overlapping fragments. A unitig is an assembly of fragments for which there are no competing choices in terms of internal overlaps. This means that a unitig is either a correctly assembled portion of a contig or it is an overcompressed assembly of several high-fidelity copies of a repeat

**What is the difference between a ‘contig’ and a ‘scaffold’? What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**

**Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

**How different do different assemblers perform for the same data?**

## Assembly evaluation
**What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**


**How does your assembly compare with the reference assembly? What can have caused the differences?**
**Why do you think your assembly is better/worse than the public one?**


## Annotation
**What types of features are detected by the software? Which ones are more reliable a priori?**
- answer

**How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**
- answer

**Why is it more difficult to do the functional annotation in eukaryotic genomes?**
- answer

**How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**
- answer

**How can you evaluate the quality of the obtained functional annotation?**
- answer

**How comparable are the results obtained from two different structural annotation softwares?**
- answer

## Mapping
**What percentage of your reads map back to your contigs? Why do you think that is?**
- answer

**What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?**
- answer

**What percentage of reads map to genes?**
**How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?**
**What do you interpret from your read coverage differences across the genome?**
**Do you see big differences between replicates?**

## Post-mapping analyses
**What is the structure of a SAM file, and how does it relate to a BAM file?**
**What is the structure of vcf and bcf files?**
**How many SNPs and INDELs do you get?**
**How is the quality of those variants?**
**What is the difference between the variant quality, the mapping quality and the fastq quality?**
**How are these variantes distributed along the genome?**

## Read counting
**What is the distribution of the counts per gene? Are most genes expressed? How  many counts would indicate that a gene is expressed?**
**In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?**

## Expression analyses
**If your expression results differ from those in the published article, why could it be?**

**How do the different samples and replicates cluster together?**

**What effect and implications has the p-value selection in the expression results?**

**What is the q-value and how does it differ from the p-value? Which one should youuse to determine if the result is statistically significant?**

**Do you need a normalization step? What would you normalize against? DoesDESeq do it?**

**What would you do to increase the statistical power of your expression analysis?**

**In the metagenomics project, the data doesn’t offer enough statistical power for adifferential expression analysis. Why not? What can you still tell from the data?**
