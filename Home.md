
### Overview
Unfortunately even with major advances in seqeuncing technology; the raw seqeunces recorded from a genome are still broke up into random small pieces. 
These small pieces of genome are known as ```reads```. Thanks to the current tech a large amount of reads can be generated from one sample.
So many reads in fact that there are enouggh to cover the whole genome several times.
This is imaginatevely called ```read coverage``` and it usually expresssed in term of times coverage ( ie enough reads to cover the genome X times ).
Although this would require you to know the genome size before sequencing so ... 
So knowing that reads cover the whole genome ( hopefully ) the reads can be overlapped in such a way that you then get the whole genome instead of just the pieces.
Conceptually, this is done by overlapping the reads and is known as ```genome assembly```
Mathematically this is done with debrujin graphs since there are often many diffrent ways to overlapp the reads.
Once reads are assembled you get longer pieces that are called contigous reagions know as ```contigs``` for short.
These reads can be of various lenghts and quality depending on the assembly method used. In the best case scenario this can cover the whole chromosome or genome also known as a gapless assembly.
Often times though contigs are just really long segments of the genome that cover "most" of the genome.

Either way once you have contigs you are satisfied with the seequences are often used to predict the genes in the organism.
this is known as ```gene annotations```. This is best done with RNA-seqeunces as well since the genes are transcribed to RNA.
Machine learning as well as AI can be used for gene predicitons as well.

Once the gene are annotated in a reasonable way the genes can be grouped by pathway with GO or KO assignment and the actual pathways of the orgainism can be viewed.

> from here there are many diffrent anaylsis that can be done such as differential explression, phylogeny assignemnt, and methylation calling but this guide will just focus on getting the base genome and annotations done.

Their are 4 main types of of tech to get the initial raw reads

> Each has its own pros and cons

* Oxford Nanopore Reads (ONT): These are the longest reads. Unfortunately these are also the least accurate. With enough coverage though this can be fixed (majority rule). Each year they get more accurate as well as the base calling algorithm is powered by a Machine Learning Algorithm.
* Pacbio Reads (HiFi ?): These reads are not as long (~1Kb) but are extremely accurate. Since they are not as long repetitive genomes can make some complete assemblies impossible.
* Illumina Reads ( Illumina / Short reads ): Very short reads ( 150 ) also extremely accurate. Usually too short to make a complete assembly but can get a large amount of coverage. Great for polishing an already assembled genome or for a PCR amplified region. Also very cheap.
* Hi-C Reads (Hi c): Short reads that are tagged for physical adjacency on a genome. Great for combining with long reads to create a complete assembly. The most common way to get a gapless telomere to telomere assembly in plants as of 2024.

### Installing the programs
Many of these programs will not be pre-installed even on a university HPC. Installing a program directly from the source code should be a last resort since many these programs will have conflicting dependent programs ( Dependencies ) as well as different versions of these dependencies. One of three package managers is usually used; [Micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html), [Python](https://pypi.org/project/pip/), and [apptainer/docker](https://apptainer.org/).