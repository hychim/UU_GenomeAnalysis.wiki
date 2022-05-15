> [markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

# **Welcome to the UU_GenomeAnalysis wiki!**

### Aims
This project is inspired by paper 4 ,"The draft genome of tropical fruit durian (Durio zibethinus)". Similar processes in the paper would be followed using the same tools or tools with same function. Due to time and resources constraint, only subset of the paper's data would be used in this project. Throughout the process of reproducing their result, we can get more familiar with different common bioinformatics tools and have deeper understanding of different methods used in these tools. We would also try to re-evaluate their biological conclusions and adapt the analyses to our own interests. This project is also a good chance for us to gain experience having our own projects and troubleshooting the struggle of real bioinformatics.

### Basic Analysis and Extra analysis
**Basic analyses**
| Name                                      | Done | Tool                | Method link |
| ----------------------------------------- |:----:| ------------------- | ---- |
| Reads preprocessing:trimming              | ✔    | Trimmomatic         | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#reads-trimming)|
| Reads preprocessing:quality check         | ✔    | FastQC              | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#fastqc)|
| Genome assembly of PacBio reads           | ✔    | Canu                | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#long-reads-assembly)|
| Correct the assembly with Illumina reads  | ✔    | BWA                 | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#short-reads-alignment)|
| Assembly quality assessment               | ✔    | QUAST               | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#genome-evaluation)|
| Structural and functional annotation      | ✔    | BRAKER+eggNOGmapper | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#annotation)|
| Differential expression analyses          | ✔    | HTSeq+DESeq2        | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#differential-expression-analyses)|

**Extra analyses**
| Name                                                | Done | Tool              | Method link |
| --------------------------------------------------- |:----:| ----------------- | ---- |
| Assembly with different parameters                  | ✔    | Canu              | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#assembly-with-different-parameters)|
| Assembly with different methods                     | ✔    | SOAPdenovo+SPAeds | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#assembly-with-different-methods)|
| Assembly evaluation with more than one method       | ✔    | MUMMERplot        | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#assembly-evaluation-with-more-than-one-method) |
| Deeper analyses of differential expression analyses | ✔    | DESeq2+BLAST      | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#deeper-analyses-of-differential-expression-analyses) |
| Transcriptome assembly                              | ✔    | Trinity           | [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/3.-Method#transcriptome-assembly) |

### Manual Question
Please refer to this [link](https://github.com/hychim/UU_GenomeAnalysis/wiki/6.-Manual-question).