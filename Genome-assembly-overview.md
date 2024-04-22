---

> This page provides a high-level overview of what we're going to do to assemble and characterize our genomes.

---

**Page Contents**
- [Summary figure](#summary-figure)
- [Read-quality assessment and filtering](#read-quality-assessment-and-filtering)
- [Assembling our genome](#assembling-our-genome)
- [Estimating the genome assembly quality](#estimating-the-genome-assembly-quality)
- [Assigning a genome-level taxonomy](#assigning-a-genome-level-taxonomy)
- [Annotating our genome](#annotating-our-genome)
---

## Summary figure
This figure depicts a simplified overview of bacterial genome sequencing and assembly:

<a href="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/genome-assembly-overview_wseq.png"><img width="95%" src="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/genome-assembly-overview_wseq.png"></a>  

You folks already performed the DNA extraction step, and the sequencing facility sequenced the DNA for us and sent us "reads" (the short fragments of DNA that were sequenced).

The below is a high-level view of the process we're going to take to go from these reads to having an assembled genome.

> **NOTE**  
> As with what we've covered so far, there are a lot of new terms and concepts mixed in here, before we even get to the coding part. Don't worry about remembering everything! This is just about exposure and general concepts right now 🙂

---

## Read-quality assessment and filtering

Sequencers attempt to read the "sequence" of DNA letters, the As, Ts, Cs, and Gs. For each base they read, they assign a quality score that serves as a measure of confidence in that base, called a [Phred quality score](https://en.wikipedia.org/wiki/Phred_quality_score). These typically range from 0-40, with higher values meaning greater confidence in the base that was called. This is a logarithmic scale, such that, if a base has an associated quality score of 20, there is a 1 in 100 chance that it is incorrect. If it has a score of 30, there is a 1 in 1,000 chance it is incorrect. Here is a summary table from the [wiki](https://en.wikipedia.org/wiki/Phred_quality_score):

<br>
<p align="center">
<img src="https://user-images.githubusercontent.com/13923308/228588357-db7ef7f2-975f-4d6b-b919-fe23dafaf1f3.png" width="60%">
</p>
<br>

### Fastq format
The data we get back from the sequencer, what we call our "raw reads", is in what's known as [fastq format](https://en.wikipedia.org/wiki/FASTQ_format). This has the sequence information and the quality information packaged together. Each "read" is comprised of four lines in this format, so one read entry would look like this:

```
@read_1
ATCGGACTT...
+
5D2#M??=H...
```

By definition, in this format:

1. the first line must begin with an '@' character followed by a unique ID
2. the second line is the sequence
3. the third line must start with a '+' character (and needn't hold anything else)
4. and the last holds the quality scores corresponding to each base in line 2, with numbers encoded as single characters


Because read-quality can vary, we will want to perform some quality assessment and read-filtering before we start working with our data. The primary outputs from this will be a filtered set of read data in new fastq files.

---

## Assembling our genome

The process of assembly involves taking the reads we get from the sequencer, finding overlaps between them, and stitching them together into longer fragments of DNA we call "contigs" (for *contig*uous sequences). 

<a href="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/assemble_genome.png"><img width="95%" src="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/assemble_genome.png"></a>  

This is not a perfect process, however. Especially with short reads ("short" being a few hundred bases), there can be situations where there is not enough information to properly assemble things, like if there is a repetitive region in the genome sequence that is longer than our reads are. In places where that happens, a contig will end as it can't confidently build anymore.

Because of problems like this, we don't typically get back one single contig holding an entire bacterial chromosome. It is much more common to get many, sometimes hundreds of contigs, in what can still be a "good" assembly that is very informative.

The primary output of the assembly process that we will move forward with will be a fasta file that holds the contigs of our assembly. The fasta format is a little similar to the fastq format described above, but simplified as it only has 2 lines per entry: 1) a "contig" ID that must be preceded by a ">" character; and then 2) the sequence. Here is an example of the first 2 entries of a fasta file:

```
>contig_1
ATGCAGCAAACC...
>contig_2
GCCTATAAGACG...
```

---

## Estimating the genome assembly quality
It is not trivial to assess the quality of a genome assembly. There is no individual metric that is perfect. But a semi-intuitive, common approach involves looking at what are known as *single-copy genes* in order to estimate how "complete" we think the genome assembly is, as well as how "contaminated" we think it is (as in if we think DNA from another organism might be mixed in there).

### Single-copy genes
Single-copy genes are genes that are present in exactly 1 copy in *most* reference genomes for the organism type we are looking at. For example, let's say we are working with an *E. coli* genome assembly. And we know from previous reference genomes that all *E. coli* genomes have exactly 1 copy of gene X. If we count 1 copy of gene X in our new assembly, we would consider that contributing to the genome being "complete". If we count multiple copies of gene X in our new assembly, we would consider that it may be "contaminated" with something else, because we don't usually see more than 1 copy of gene X in a single *E. coli* genome. 

Doing this with 1 gene as in the above example isn't very useful, but when we do this with dozens or over a hundred single-copy genes, it becomes a much more reliable and useful metric. It's still not perfect, of course, because biology is messy and some genomes really do have multiple copies or could legitimately be missing the "single-copy" target genes we are using. And these single-copy genes can also be located near each other, somewhat ruining the assumption that their presence is necessarily indicative that the entire starting genome is present in our assembly. 

Recently, the folks who developed the gold-standard program for doing this with microbial genomes (called checkm, which used the above single-copy gene method), released [checkm2](https://github.com/chklovski/CheckM2), which is a more robust way of estimating completeness and contamination that is based on machine learning trained on a matrix of things such as functional annotations, amino-acid usage, and other properties of trusted reference genomes. 

Our primary outputs from this step are estimates of completeness and contamination for our genome.

---

## Assigning a genome-level taxonomy

Biological taxonomy is the process of classifying organisms within a specific hierarchical structure, e.g., Domain, Phylum, Class, Order, Family, Genus, and Species (and sometimes more groupings between those). There are multiple ways to try to assign the taxonomy of something. With microbes, in the past it had been done based on biochemical tests and observed characteristics, then shifting to using a single gene when sequencing became more prominent, and today it can also be done using more of the entire genome, which is called *phylogenomics*. [Phylogenomics](https://astrobiomike.github.io/genomics/phylogenomics) involves inferring the evolutionary relationships between organisms based on portions of their genomes. The [Genome Taxonomy Database](https://gtdb.ecogenomic.org/) has been the primary driving force in redefining the taxonomy of bacteria and archaea based on phylogenomics. We will be using their database and tool to assign taxonomy to our newly assembled genomes.

Our primary output from this is a taxonomy assigned to our genome.

---

## Annotating our genome

Genome annotation involves identifying where features like genes are located in a genome sequence, and then can also involve trying to functionally annotate those features, like adding what we think a particular gene might do. The primary outputs from this include multiple file formats that describe the locations of features in our genome and if they have any functional information associated with them.

---
---

**Next we will actually do all of this on the [Genome assembly code page](genome-assembly-code) 👍**

---