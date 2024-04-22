---

> This page holds our code for when we assemble and characterize our genome. A general overview of the process is described on [this page](genome-assembly-overview).

---

**Page Contents**
- [A super-quick introduction to conda](a-super-quick-introduction-to-conda)
- [Setting up our starting environment](#setting-up-our-starting-environment)
- [WGS Pipeline Overview](#whole-genome-sequencing-wgs-pipeline-overview)
- [Read-quality assessment and filtering](#read-quality-assessment-and-filtering)
- [Running the assembly](#running-the-assembly)
- [Estimating the genome assembly quality](#estimating-the-genome-assembly-quality)
- [Assigning a genome-level taxonomy](#assigning-a-genome-level-taxonomy)
- [Annotating our genome](#annotating-our-genome)
- [Okay, now what?](#ok-now-what)

---

**To begin doing the work on this page, we first need to open up our terminal window in our specific cloud environment as detailed [on this page](accessing-our-cloud-computers) and perform the step below.** 

Once we are in our terminal environment, it is essential that we copy and paste the line next to our name in the table on [that page](accessing-our-cloud-computers) so we set a variable (like you learned about doing the Unix Crash Course ahead of time) that specifies our specific genome ID. The example code below for us to follow uses that variable, so if we don't do this, we will get errors from the code reminding us 🙂

After copying and pasting the line setting the variable for our name from [this page](accessing-our-cloud-computers), we can check it is set properly like so:

```bash
echo ${GENOME_ID}
```

> A note on the `{}` brackets after the `$` and before our variable name. It's not always necessary to include the `{}` brackets, but including them like above can sometimes be necessary, like when we will be sticking our variable together with other things – which we'll be doing on this page. 
> 
> For example, say we wanted to append "_table" to the end of our variable. If we try to do that without the brackets:
> 
> ```bash
> echo $GENOME_ID_table
> ```
> 
> It returns nothing. This is because it's trying to find a variable called "GENOME_ID_table", which doesn't exist. 
> But if we surround the part of the string that is our variable with brackets, like this:
> 
> ```bash
> echo ${GENOME_ID}_table
> ```
> 
> It knows to just interpret "GENOME_ID" as a variable, and then attach the rest of the text we added.

Be sure to double-check that `echo ${GENOME_ID}` is printing out the ID you are supposed to have, which is also listed in that same table on [this page](accessing-our-cloud-computers). If that prints out the genome ID associated with your name, you are all set. If it prints out nothing, or the wrong genome ID, try copying and pasting the line again from the table, and let me know if the problem continues. It is important this is set up properly with *your* correct genome ID 👍

---

## A super-quick introduction to conda
[Conda](https://conda.io/docs/) is a package and environment manager that is by far the easiest way to handle installing most of the tools we want to use in bioinformatics. It helps with installing things, but, just as valuable, it helps keep things in different environments. It's not unusual, for example, to need one program that requires a python 2 version to work, and to also need another program that requires a python 3 version to work. Having those in the same environment either wouldn't work at all, or would be incredibly complicated. Instead, we can put each program in its own environment, so each one has the correct python version it needs while avoiding any version conflicts.

As mentioned, we'll be using conda to help with this. So we'll be doing a lot of commands like `conda activate` to enter a specific environment, and then `conda deactivate` to leave it when we're done with it. If we are trying to run something and we're getting an error that says something like "command not found", it might be because we forgot to change the environment we were working in. 

Let's look at an example. When we first connect to our cloud computer and open a terminal, the start of our prompt should say "(base)", which tells us we're in the "base" conda environment (just the general starting one).

In that base environment, if we run this to try to get the version of the `fastqc` program: 

```bash
fastqc --version
```

It will give us a command-not-found error.

If we first enter into the conda environment that holds that program, then the computer is able to find it. The `fastqc` program happens to be in an environment called `qc`, and here is how we activate it:

```bash
conda activate qc
```

Now we can use the program. Let's first just try to check the version again:

```bash
fastqc --version
```

When we are done with an environment, it is good practice to deactivate it before activating a different one. Here is how we do that:

```bash
conda deactivate
```

And we should see our prompt change back to "(base)" at the front. It will help to pay attention to what it says at the front of our prompt as we move through this page, as a way to make sure we have the correct environment activated.

You can see how all the programs and these environments were installed on [this page](bioinformatics-tools-used), and there is a more detailed [introduction to conda here](https://astrobiomike.github.io/unix/conda-intro) if interested in the future. It is definitely something worth knowing about if you spend some time working at the command line 👍 

---

## Setting up our starting environment

**Creating and entering a new working directory**

```bash
mkdir -p ~/genome-assembly
cd ~/genome-assembly
```

<br>

**Making some of the directories we are going to use to keep our files organized**

Previously, we used `mkdir` with just one argument, in order to make one directory. But we can add multiple arguments like this to create all the directories at once.

```bash
mkdir -p raw-reads fastqc-outputs assembly \
         filtered-reads bakta-output
```

The `-p` option just tells it to do it without reporting an error to us if a directory exists already, which can be helpful if we end up running this line again for any reason.

<br>

**Copying over the starting reads**  

Remember from the Unix Introduction that the `?` represents any character, so this will grab both the the R1 file and the R2 file for our reads and copy them into the location specified by the last positional argument.

```bash
cp /opt/shared/our-data/${GENOME_ID}_R?.fastq.gz raw-reads/
ls raw-reads/
```

---
> **NOTE**  
> Links to documentation for all the programs we are using and how they were installed, with which versions, can be found on [this page](https://github.com/AstrobioMike/JPL-2024-PRISM/wiki/bioinformatics-tools-used).

---

## Whole Genome Sequencing (WGS) Pipeline Overview

<a href="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline.png"><img width="95%" src="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline.png"></a>  

---

## Read-quality assessment and filtering

Activating our conda environment for doing the quality control:

```bash
conda activate qc
```

<br>

### Running fastqc on starting reads

<a href="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline_raw.png"><img width="95%" src="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline_raw.png"></a>  


```bash
fastqc -t 2 -o fastqc-outputs/ raw-reads/*.gz
```

> **CODE BREAKDOWN**
> - `fastqc` - the base command we are using
>   - `-t` - where we specify how many to run in parallel (saying 2 here to run both input files at the same time)
>   - `-o` - where we specify the output directory
>   - `raw-reads/*.gz` - a positional argument where we specify the input reads, here using the `*` wildcard to grab everything that ends with ".gz"

This produces an HTML page that we can open by clicking the Folder icon on the left bar to open the File Browser in the side window:
<br>

<p align="center">
<img src="https://user-images.githubusercontent.com/13923308/228316085-766ad746-443a-433c-9956-2b6b25f4c8ac.png">
</p>
<br>


Then if we navigate to the `fastqc-outputs` directory, we can double-click on the files with the HTML5 icon to open them:

<br>

<p align="center">
<img src="https://user-images.githubusercontent.com/13923308/228319068-79b95aa5-01ef-45c9-802a-bb90947a2621.png">
</p>
<br>
<br>

<p align="center">
<img src="https://user-images.githubusercontent.com/13923308/228319533-3d830232-94e0-4278-bc7f-28eaae9f5d86.png">
</p>
<br>

There are many modules included in the fastqc program, with the documentation for each linked on [this page](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/). **It is important to note that although these modules are summarized in a pass/fail fashion, those indicators are based on expecting the data are completely random and diverse, which is often not the case depending on the type of sequencing we are doing. And it's not the case with isolate genome sequencing like we've done here.** You can imagine if we were sequencing many copies of one gene type, this would also not be random and diverse, and a lot of these modules may fail. So it's not necessarily a problem if something isn't green, this just provides an overview of our data from many angles. If something comes up that we do think is a problem, we can let that guide us in our quality filtering/trimming efforts.

Start with looking at the Basic Statistics box at the top for both the forward and reverse reads. Are there the same number of reads in each? Should that be expected?

Next look at the [Per base sequence quality module](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/2%20Per%20Base%20Sequence%20Quality.html) for each set of reads. For these, the x-axis represents the position in the read (left being the start and right being the end), and the y-axis represents the quality score (with higher values meaning greater confidence the base is correct). From the [documentation page](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/2%20Per%20Base%20Sequence%20Quality.html), find out what in these figures represents the mean. Then see what the mean quality score is at the start and end of the reads. Does it change? It is not unusual for the reverse reads to have lower quality scores at their ends than the forward reads, is there any difference between the forward and reverse reads in your case?

Many library types that use random primers (like those used in whole-genome sequencing which we've done here) will still introduce a slight bias at the start of the reads. So it is expected for this type of data that we should see a warning or even a failure for the [Per base
sequence content module](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/4%20Per%20Base%20Sequence%20Content.html).

It's also not uncommon to see a warning or error on the [Per sequence GC content module](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/5%20Per%20Sequence%20GC%20Content.html) for this data. Generally, if our curve is smooth and there aren't multiple peaks, we likely don't need to worry about this module.

A warning or error for [Sequence duplication levels](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/8%20Duplicate%20Sequences.html) is also expected with many types of data, including our data here. This by itself would not necessarily be a cause for concern, unless maybe it were accompanied by a failure in the [Adapter content module](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/10%20Adapter%20Content.html) for example. 

The [Adapter content module](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/10%20Adapter%20Content.html) searches for the presence of commonly used adapter sequences (which are entirely technical and not biologically meaningful). If we do have an adapter content problem right now, it is likely they will be trimmed automatically by the quality filtering program we are going to use.

We'll look at the fastqc outputs of our quality-filtered reads after we run that program to see if/how they changed.

> **REMINDER**  
> To note again, these fastqc modules are summarized in a pass/fail fashion, but whether or not a given module is a concern for us really depends on the type of data we are working with, and often can need to be considered with other module results too. It helps to look at each of the [fastqc module documentation pages here](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/), of which many have notes about what might be expected to trigger a warning or failure when it isn't really a problem for our data.

<br>

### Running fastp to quality-filter our reads

<a href="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline_filter.png"><img width="95%" src="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline_filter.png"></a>  


> **NOTE**  
> The `\` characters in codeblocks like below just tell the command-line to ignore the following return character. This is done so we can see all the code without it becoming really long on one line. The entire codeblock can be copied and pasted and it will still work properly with these included 👍

```bash
fastp -i raw-reads/${GENOME_ID}_R1.fastq.gz \
      -I raw-reads/${GENOME_ID}_R2.fastq.gz \
      -o filtered-reads/${GENOME_ID}_R1_filtered.fastq.gz \
      -O filtered-reads/${GENOME_ID}_R2_filtered.fastq.gz \
      --low_complexity_filter
```

> **CODE BREAKDOWN**
> - `fastp` - the base command we are using
>   - `-i` - where we specify the forward input reads
>   - `-I` - where we specify the reverse input reads
>   - `-o` - where we specify the output forward reads
>   - `-O` - where we specify the output reverse reads
>   - `--low_complexity_filter` - this filters out reads that have highly repetitive sequences that are likely not biological (described [here](https://github.com/OpenGene/fastp#low-complexity-filter))

**Looking at the output, about how many read-pairs were filtered out for your sample?**

We can see this produced new filtered read files located in the output directory we specified:

```bash
ls filtered-reads/
```

<br>

### Running fastqc on filtered reads

```bash
fastqc -t 2 -o fastqc-outputs/ filtered-reads/*.gz
```

Just as described above, use the file-browser on the left to open up the R1 and R2 filtered html files and take a look at them. Are there fewer reads overall now? If your data had adapters before, as noted in the Adapter content module in the fastqc page, were they removed by the `fastp` program we used?

We are now done with the `qc` environment, so here we are going to deactivate it.

```bash
conda deactivate
```

---

## Running the assembly

<a href="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline_assemble.png"><img width="95%" src="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline_assemble.png"></a>  


Now that we've done some generic quality filtering of our reads, we can proceed with the process of assembling our genome. As discussed, this is involves finding overlapping segments of our reads and stitching them together to make longer stretches of DNA called contigs. 

First we are activating our environment that holds the programs we need:

```bash
conda activate assembly
```

And here is how we would run our assembly with the `spades` program. This is commented out because it can take 30 to 60 minutes on some of our genomes.

```bash
# spades.py -1 filtered-reads/${GENOME_ID}_R1_filtered.fastq.gz \
#           -2 filtered-reads/${GENOME_ID}_R2_filtered.fastq.gz \
#           --isolate -o spades-output/ -t 16
```

> **CODE BREAKDOWN**
> - `spades.py` - the base command we are using
>   - `-1` - where we specify the forward input reads
>   - `-2` - where we specify the reverse input reads
>   - `--isolate` - here we are telling `spades` this is an isolate genome assembly, which adjusts some parameters it uses to make decisions while assembling
>   - `-o` - where we specify the output directory
>   - `-t` - where we tell spades how many jobs to run in parallel to try to speed things up

Because we skipped that for time purposes, here we are going to copy over a pre-run version that was done exactly as noted above. The main output assembled file is called "contigs.fasta". Here we are making a copy of that file with a sample-specific name and putting it into the "assembly/" directory we created earlier:

```bash
cp /opt/shared/our-data/processed/${GENOME_ID}/spades-output/contigs.fasta \
   assembly/${GENOME_ID}-full-spades.fasta
```

```bash
ls assembly/
```

### Generating a summary of our assembly

It can be helpful to generate some summary statistics about our assembly. There is no one metric that can tell us if an assembly is good or not, but there are several things that can give us different information about it. Here is a program to generate some of those for our assembly:

```bash
bit-summarize-assembly -o assembly/${GENOME_ID}-assembly-stats.tsv \
                       assembly/${GENOME_ID}-full-spades.fasta
```

> **CODE BREAKDOWN**
> - `bit-summarize-assembly` - the base command we are using
>   - `-o` - where we specify the output file name
>   - then the positional argument is our input fasta file

And we can look at that file with `cat`:

```bash
cat assembly/${GENOME_ID}-assembly-stats.tsv
```

But that's not going to be organized for us very nicely. We can use the `column` command to organize things for us a little more nicely:

```bash
column -t -s $'\t' assembly/${GENOME_ID}-assembly-stats.tsv
```

> **CODE BREAKDOWN**
> - `column` - the base command we are using
>   - `-t` - telling the program to try to make a table
>   - `-s $'\t'` - this is the funny looking way we have to tell the program the separator it should expect is the tab character

With a microbial genome, if all things were perfect, we would get the entire genome on one single contig. But this isn't really feasible, especially with short-read sequencing like we did here. But still, having fewer, longer contigs is generally speaking a better outcome than having more, shorter contigs. 

These are just some summary metrics of what this assembly looks like. If we know what organism type our genome comes from, and we have other trusted reference genomes for that organism type, we could get an idea here of if it looks like we have the whole genome (which we'll try to do a little later). We can also see the size of the largest and smallest contigs recovered.

N50 and L50 are two common summary metrics of an assembly, which seem more confusing than they are at first. The [wikipedia page](https://en.wikipedia.org/wiki/N50,_L50,_and_related_statistics) gives a concise example that is slightly paraphrased here:

Let's say we have an assembly that is a total of 54 bases, made up of 9 contigs, with these lengths: `2, 3, 4, 5, 6, 7, 8, 9, and 10`

When talking about L50 or N50, the "50" is referring to 50% of the total number of bases in the assembly. 50% of this example is `54 * 0.5 = 27`. So with that marker of 27 bases in mind, let's break each of these down:

- *L50 is a statistic stating that 50% of the entire assembly is contained in `X` of the largest contigs.* So if the length we need to meet or exceed is 27, we would add up the longest contigs until we cross that number - which would be `10 + 9 + 8 = 27`. Thus, 50% of the assembly is held in 3 contigs, so the L50 would be 3.

- *N50 is a statistic stating that 50% of the entire assembly is contained in contigs with `X` length or larger.* We know from above that 3 contigs are needed to reach that 50%-of-the-assembly threshold, so here we just want to report the length of the shortest of those. So the N50 would be `8` (which is the size of the contig, along with all larger contigs, that contains at least 50% of the total assembly).

As mentioned, no metric is perfect for summarizing an assembly, and these numbers are really comparable across assemblies of different samples or genomes (because different genomes will assemble differently based on their content). But these are some of the common things that are used to try to summarize them.

### Filtering out small contigs
Some contigs that assembled are likely to be very small, and not that informative. So often we will want to run a filtering step where we remove short contigs. There is no set number that is always appropriate, but using 500 or 1,000 as a minimum length is common. We'll use 1,000 here:

```bash
bit-filter-seqs-by-length -i assembly/${GENOME_ID}-full-spades.fasta \
                          -o assembly/${GENOME_ID}-spades.fasta \
                          -m 1000
```

> **CODE BREAKDOWN**
> - `bit-filter-seqs-by-length` - the base command we are using
>   - `-i` - where we specify the input file name
>   - `-o` - where we specify the output file name
>   - `-m` - specify the minimum contig length to keep


**What percent of total contigs were retained for your sample?**

It's not unusual for that to remove a lot of contigs, but since they are small, it's probably not a lot in terms of the total size. Let's run another summary of both assemblies (the original and this filtered one) to see how they compare:

```bash
bit-summarize-assembly -o assembly/${GENOME_ID}-both-assemblies-stats.tsv \
                       assembly/*.fasta
```

> **CODE BREAKDOWN**
> - `bit-summarize-assembly` - the base command we are using
>   - `-o` - where we specify the output file name
>   - then, by using the `*` wildcard, it is finding all files that end with ".fasta" in the "assembly/" directory and passing those in as positional arguments

And we can look at that file with `column` like we did above:

```bash
column -t -s $'\t' assembly/${GENOME_ID}-both-assemblies-stats.tsv
```

> **CODE BREAKDOWN**
> - `column` - the base command we are using
>   - `-t` - telling the program to try to make a table
>   - `-s $'\t'` - this is the funny looking way we tell the program the separator it should expect is the tab character

**What was the total length of your initial assembly? What is the total length of the filtered one?**

We'll be using the filtered genome moving forward, so we're going to delete the unfiltered one here (just because having only one in this location simplifies something we run later):

```bash
rm assembly/${GENOME_ID}-full-spades.fasta
```


Now let's exit this particular environment:

```bash
conda deactivate
```

---

## Estimating the genome assembly quality

We are using the program checkm2 to estimate the quality, first let's activate the proper environment:

```bash
conda activate checkm2
```

Then here is how we can run the quality estimation, this might take a little different amount of time for each of us, but likely no more than 5 minutes at most:

```bash
checkm2 predict --threads 16 --input assembly/${GENOME_ID}-spades.fasta \
                --output-directory checkm2-output 
```

> **CODE BREAKDOWN**
> - `checkm2` - the base command we are using
>   - `predict` - a sub-command of `checkm2` we are telling the program to use
>     - `--threads` - where we can specify how many jobs to run in parallel when possible
>     - `--input` - where we specify the input assembly file
>     - `--output-directory` - where we specify the output directory to store the results


There are a few files produced by this, we can see them in the output folder we specified:

```bash
ls checkm2-output/
```

The primary output info we are interested in right now is in the quality_report.tsv file, which we'll use the `cut` program to grab the columns we want:

```bash
cut -f 1-3 checkm2-output/quality_report.tsv | column -t
```

> **CODE BREAKDOWN**
> - `cut` - the base command we are using
>   - `-f` - telling the program which columns we want, when separated with a dash like this (`1-3`), it takes all in between too
>   - `checkm2-output/quality_report.tsv` the final positional argument is the file we want to act on
> - `| column` - then we are "piping" the output of the `cut` command into the `column` command to try to format things a little more nicely for readability
>   - `-t` - telling the `column` program to try to make a table (we didn't need the `-s $'\t'` here because there are no spaces in the file, so separating on only "whitespace", the default, works)

As we discussed earlier on the [genome assembly overview page](genome-assembly-overview), these estimates are based upon what closely related genomes look like. But biology is messy, and it does what it wants. So these are not perfect, and it is not uncommon for a "complete", clean (not-contaminated) genome to have less than 100% estimated completeness and greater than 0% estimated contamination, but they are still very useful summary metrics as to the overall quality. 

**What were the estimated completeness and contamination values for your assembly?**

Let's deactivate that environment:

```bash
conda deactivate
```

---

## Assigning a genome-level taxonomy

<a href="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline_taxonomy.png"><img width="95%" src="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline_taxonomy.png"></a>  


Here we will use the Genome Taxonomy Database (a comprehensive bacterial and archaeal taxonomic database) to assign taxonomy to our isolate genome. 

This might take only about 10 seconds or up to maybe a few minutes for some of our genomes (depending on how similar our genome is to the genomes in the reference database). Here is how we can activate the conda environment and then run the program:

```bash
conda activate gtdbtk
```

```bash
gtdbtk classify_wf --genome_dir assembly/ --out_dir gtdb-output \
                   --mash_db /opt/shared/gtdbtk/gtdb-tk.msh \
                   -x fasta --cpus 16
```

> **CODE BREAKDOWN**
> - `gtdbtk` - the base command we are using
>   - `classify_wf` - a sub-command within the `gtdbtk` program we are using
>     - `--genome_dir` - where we specify the directory holding the input genome(s) we want to classify
>     - `--out_dir` - where we specify the output directory
>     - `--mash_db` - where we specify a reference database that is used
>     - `-x` - where we specify the extension of the genome files we want it to work on (here, "fasta")
>     - `--cpus` - where we specify the number of cpus to use when it can run jobs in parallel



Which has quite a bit in it, but we can cut out the first two columns which have our input genome filename prefix and the assigned taxonomy like so:

```bash
cut -f 1,2 gtdb-output/gtdbtk.bac120.summary.tsv | column -t
```

And we should see the taxonomy at all the standard ranks, from Domain ("d__") down to Species ("s__") – if it was able to classify down to the species level. If our newly sequenced genome isn't similar enough to anything else in the reference database, it may not have a species designation, or genus, and so on, depending on how different it is.

**What taxonomy was assigned to your assembly?**

If you do have a species designation, go to [NCBI's genome page](https://www.ncbi.nlm.nih.gov/genome) and search for that genus and species. If you don't have a species designation, try searching for the genus, or whatever is listed last. If you can get to a page similar [to this](https://www.ncbi.nlm.nih.gov/datasets/genome/?taxon=76853), but that is appropriate for your taxonomy, then you might be able to scan across a table looking at some reference genome sizes reported for that organism type, such as this example here for *Solibacillus silvestris*:

<p align="center">
<img src="https://github.com/AstrobioMike/JPL-2024-PRISM/assets/13923308/79476370-d2e3-4cc8-8bdd-aba8cbbaf279">
</p>
<br>

Don't worry if you have trouble finding an NCBI page helpful for your organism type, some may not be available.

If you are able to find some reference sizes, how do those reported size values compare to the genome assembly size you got? We can see that again in this file (called "Total length" here):

```bash
column -t -s $'\t' assembly/${GENOME_ID}-both-assemblies-stats.tsv
```

Now we can deactivate that environment:

```bash
conda deactivate
```

---

## Annotating our genome

<a href="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline_annotate.png"><img width="95%" src="https://github.com/AstrobioMike/JPL-2024-PRISM/blob/main/images/WGS_pipeline_annotate.png"></a>  


As we discussed on the [Genome assembly overview page](genome-assembly-overview), genome annotation involves identifying where features like genes are located, and can also involve trying to functionally annotate those features, like adding what we think a particular gene might do. 

This is another step that can take up to 30 minutes for some of our genomes, so instead of running it live, we are going to copy over the primary output table to take a look at it, but here is how we would activate the environment it is in and run it:

```bash
# conda activate bakta
# bakta --output bakta-output -t 16 assembly/${GENOME_ID}-spades.fasta
```

> **CODE BREAKDOWN**
> - `bakta` - the base command we are using
>   - `--output` - where we specify the output directory to store results
>   - `-t` - where we specify how many jobs to run in parallel
>   - the last positional argument is the input assembly fasta file

Details of the `bakta` workflow can be found [here](https://github.com/oschwengers/bakta#annotation-workflow).

This produces quite a few outputs, mostly multiple formats of the annotations that might be useful to have for different downstream programs. Here we will copy over the primary output table produced by the above command:

```bash
cp /opt/shared/our-data/processed/${GENOME_ID}/bakta-output/${GENOME_ID}-spades.tsv \
   bakta-output/
```

To get an idea of what these annotations look like, we'll print out the first 15 lines with `head`, and then pipe (`|`) that into our `cut` command to keep it smaller and more readable:

```bash
head -n 15 bakta-output/${GENOME_ID}-spades.tsv | cut -f 1-8 | column -t -s $'\t'
```

---

## Ok, so now what?

This was all standard processing for assembling and annotating a bacterial or archaeal genome. If there were specific functions we were interested in, we could start looking for them. Or if there were specific questions we already had about our genome, like maybe how it compares to some other genomes, we could start investigating those questions. Often, if we are sequencing a new genome, the above may be all we might want to do for now. And next we might just want to upload our assembly and annotations to some database so that it is archived and available to the world 👍 

---