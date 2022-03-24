## Format suggested by ta
overview

which analyses are used 

time frames

data management

# Project Planning

## Aims
- What is the aim of your project? What question(s) do you want to answer with your
research?
   - This project is inspired by paper 4 ,"durian blalalalla". Similar processes in 
     the paper would be followed with using the same tools or tools with similar function.
## Analyses
- What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?

1. Read quality control using FastQC (for short reads) and blalala (for long reads)
2. Read preprocessing (for short reads)
3. Genome assembly using Canu (for long reads) and Pilon for improving 
4. RNA assembly for gene expression using Trinity
5. Assembly evaluation
6. Annotation using BRAKER?
7. Homology search (to show how similar 2 or more organisms are)
8. Mapping using STAR and BWA? (we dont have reference genome, can we align it to cotton?)
9. post mapping analysis
10. Read counting for RNA seq
11. Expression analyses using DESeq2
12. Visualization of the genomes

## Time Plan
- What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyze the data?

### Analysis time estimation
| Analysis                | Software | Running Time         | Remark                             |
| ----------------------- | -------- | -------------------- | ----------------------------------- |
| Read Quality Control    | FastQC   | ~15 minutes          | For both long reads and short reads |
| DNA assembly            | Canu     | ~17hours(4 cores)    | For long reads |
| DNA assembly            | Pilon    | ~30 minutes(2 cores) ||
| RNA assembly            | Trinity  | ~5.5 hours           ||
| Assemble evaluation     | tomato   | SRA049915            ||
| Annotation              | BRAKER   | ~X hours             ||
| Aligner                 | BWA      | ~1 hour              ||
| Aligner                 | STAR     | ~15 minutes(8 cores) ||
| Differential Expression | DESeq2   | Variable             ||

### Time plan
| Week   | Date       | Task                    | Done |
| ------ | ---------- | ----------------------- | :--: |
| Week 1 | 2022-xx-xx | Read Quality Control    |  ✓   |
| Week 1 | 2022-xx-xx | Read Quality Control    |  -   |
| Week 1 | 2022-xx-xx | Read Quality Control    |  -   |
| Week 1 | 2022-xx-xx | Read Quality Control    |  -   |
| Week 1 | 2022-xx-xx | Read Quality Control    |  -   |
| Week 1 | 2022-xx-xx | Differential Expression |  -   |

## Data Organization
- What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)

- How will you organize your data? (see “Project Organization”)

### SRA table
| Binary Name          | Common name | SRA id    |
| -------------------- |-------------| ----------|
| Musa acuminata       | banana      | SRA259656 |
| Mangifera indica     | mango       | SRA289054 |
| Persea americana     | avocado     | SRA172282 |
| Solanum lycopersicum | tomato      | SRA049915 |
| Vaccinium corymbosum | blueberry   | SRA145423 |
