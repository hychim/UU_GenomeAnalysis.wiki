> [markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

# **Welcome to the UU_GenomeAnalysis wiki!**

### Aims
This project is inspired by paper 4 ,"The draft genome of tropical fruit durian (Durio zibethinus)". Similar processes in the paper would be followed using the same tools or tools with same function. Due to time and resources constraint, only subset of the paper's data would be used in this project. Throughout the process of reproducing their result, we can get more familiar with different common bioinformatics tools and have deeper understanding of different methods used in these tools. We would also try to re-evaluate their biological conclusions and adapt the analyses to our own interests. This project is also a good chance for us to gain experience having our own projects and troubleshooting the struggle of real bioinformatics.

### Basic Analysis and Extra analysis
**Basic analyses**
| Name                                      | Done | Tool                | link |
| ----------------------------------------- |:----:| ------------------- | ---- |
| Reads preprocessing:trimming              | ✔    | Trimmomatic         ||
| Reads preprocessing:quality check         | ✔    | FastQC              ||
| Genome assembly of PacBio reads           | ✔    | Canu                ||
| Correct the assembly with Illumina reads  | ✔    | BWA                 ||
| Assembly quality assessment               | ✔    | QUAST               ||
| Structural and functional annotation      | ✔    | BRAKER+eggNOGmapper ||
| Differential expression analyses          | ✔    | HTSeq+DESeq2        ||

**Extra analyses**
| Name                                                | Done | Tool              | link |
| --------------------------------------------------- |:----:| ----------------- | ---- |
| Assembly with different parameters                  | ✔    | Canu              ||
| Assembly with different methods                     | ✔    | SOAPdenovo+SPAeds ||
| Assembly evaluation with more than one method       | ✔    | MUMMERplot        ||
| Deeper analyses of differential expression analyses | ✔    | DESeq2+BLAST      ||
| Transcriptome assembly                              | ✔    | Trinity           ||


