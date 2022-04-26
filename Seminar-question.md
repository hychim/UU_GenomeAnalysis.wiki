# Practical information About Software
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

**How can this affect your future analyses and results?**

**How is the quality of your data after trimming?**
- The average quality is higher now.

**What do the LEADING, TRAILING and SLIDINGWINDOW options do?**
- LEADING:3          -> remove bases with quality below 3 started from 5’ end
- TRAILING:3         -> remove bases with quality below 3 started from 3’ end 
- SLIDINGWINDOW:4:15 -> set the size of sliding window to 4, and cutoff when average quality below 15
- MINLEN:36          -> discards reads that are shorter than 36bp after cutoff


## Genome and Metagenome Assembly
**What information can you get from the plots and reports given by the assembler (if you get any)?**
- We don't get any plots or reports from the assembler in this project.
- But if we can get that, it can show

**What intermediate steps generate informative output about the assembly?**

**How many contigs do you expect? How many do you obtain?**

**What is the difference between a ‘contig’ and a ‘unitig’?**


**What is the difference between a ‘contig’ and a ‘scaffold’? What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**

**Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

**How different do different assemblers perform for the same data?**

## Assembly evaluation
**What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**


**How does your assembly compare with the reference assembly? What can have caused the differences?**
**Why do you think your assembly is better/worse than the public one?**

**When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?**

## Binning
**Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?**

**Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.**

**Do the numbers add up? Is this expected? What does it mean?**

## Binning evaluation
**How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?**
- answer

**What is the difference between the estimates of “contamination” and “heterogeneity”?**
- answer

**How precise are the taxonomic ID’s you initially got?**
- answer

**Is it useful to have a rough ID of your assembled genome? Why?**
- answer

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

## Homology search
**How relevant is the output format that you choose?**
- answer

**How do the resulting hits vary when you change the minimum e-value?**
- answer

**How is the alignment score calculated?**
- answer

**How important is the number of threads when you blast against a database, or against a particular sequence?**
- answer

## Phylogenetic placement
**How precise are the taxonomic ID’s you got?**
- answer

**How could you improve them?**
- answer

**What are the implications of erroneous IDs to the analyses?**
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
