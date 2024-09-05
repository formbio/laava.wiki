# Purpose and scope

LAAVA is a software package and executable bioinformatics workflow for the analysis of recombinant adeno-associated virus (rAAV) products by long-read sequencing.

This document describes the LAAVA software package to support testing and verification by developers and users.

# Overview

The LAAVA workflow characterizes the identity, purity, and heterogeneity of rAAV products by analysis of PacBio long-read sequencing data. Sequencing read alignments are used to identify full-length sequences, potential contaminants such as truncated reads and chimeras, and small sequence variants (substitutions, insertions, and deletions), and generate a visual report of each sample’s alignment-based characteristics along with supporting data files.

## References

For DNA library preparation prior to sequencing, see:
* [Procedure & checklist - Preparing multiplexed AAV SMRTbell libraries using SMRTbell prep kit 3.0](https://www.pacb.com/wp-content/uploads/Procedure-checklist-Preparing-multiplexed-AAV-SMRTbell-libraries-using-SMRTbell-prep-kit-3.0.pdf)

For a discussion of the workflow's internal steps, see:
* [Tutorial: Analyzing AAV Data](https://github.com/Magdoll/AAV/wiki/Tutorial:-Analyzing-AAV-Data#4-aav-classification)

For more detailed definitions of AAV-related concepts, see:
* [AAV Data Dictionary](https://www.formbio.com/aav-data-dictionary)

# Definitions
Term|Definition
---:|----------------
Flip/Flop|One ITR is formed by two palindromic arms, called B–B' and C–C', embedded in a larger one, A–A'. The order of these palindromic sequences defines the flip or flop orientation of the ITR. ([Read more](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5655423/))


## AAV types

Assigned Type|Definition
------------:|----------------------------------------------------
scAAV        |Self-complementary AAV where one half of the payload region is a reverse complement of the other, resulting in an intra-molecular double-stranded DNA template. A sequencing read is inferred as scAAV if it has both a primary and supplementary alignment to the vector genome.
ssAAV        |AAV where the resulting DNA template is expected to be single-stranded, as opposed to self-complementary. A sequencing read is inferred as ssAAV if it has a single alignment to the AAV genome and no complementary secondary alignment.
other        |Read consists of a fragment mapping to the vector but with unexpected polarities (e.g. +,-,- or +,+,+) and cannot be well-defined at the moment. This means that the algorithm was not able to distinguish the read either as ssAAV or scAAV by the definitions above, usually due to multiple supplementary alignments on the vector region or other unusual alignment features.
host         |Read originates from the host genome that is given (e.g. hg38, CHM13).
repcap       |Read originates from the repcap plasmid. The Rep gene encodes four proteins (Rep78, Rep68, Rep52, and Rep40), which are required for viral genome replication and packaging, while Cap expression gives rise to the viral capsid proteins (VP; VP1/VP2/VP3), which form the outer capsid shell that protects the viral genome, as well as being actively involved in cell binding and internalization.
helper       |Read originates from the helper plasmid. In addition to Rep and Cap, AAV requires a helper plasmid containing genes from adenovirus. These genes (E4, E2a and VA) mediate AAV replication.
chimeric     |Read consists of fragments that map to one or more "genomes" (e.g. vector and host; helper and repcap).

*Note:* Even though ssAAV distinguishes one ITR as the wildtype (wtITR) and the other as the mutated ITR (mITR), we will still refer to them as "left ITR" and "right ITR". For example, "left-partial" would be equivalent to "mITR-partial" in the case where the mITR is the left ITR based on the given genomic coordinates.


## AAV subtypes

Assigned Subtype|Definition
---------------:|----------------------------------------------------------------
full            |Read alignment includes the entire ITR-to-ITR target vector sequence.
left-partial    |Read aligns to a fragment of the vector originating from the left (upstream) ITR of the vector while not covering the right ITR.
right-partial   |Read aligns to a fragment of the vector originating from the right (downstream) ITR of the vector while not covering the left ITR.
partial         |Read aligns to a fragment of the vector originating from within the ITR sequences.
vector+backbone |Read aligns to a fragment including the vector as well as plasmid backbone sequence. May imply read-through beyond the right ITR, or reverse packaging if the alignment is to only the left ITR and backbone.
backbone        |Read aligns to a fragment originating solely from the plasmid backbone sequence.
snapback        |Read (in ssAAV only) consists of a double-stranded, sub-genomic fragment including only one ITR and read alignments in both (+) and (-) polarities. This configuration may emerge from events such as DNA nicks, DNA damage, template switching, and a nicking break and non-homologous end joining of the vector genome during replication.


# Interfaces

LAAVA is primarily run as a Nextflow workflow, given a fixed set of inputs to produce outputs as both consolidated summary reports and a number of supplementary data files.

## Inputs

Description | Format | Expected source
------------|--------|-----------------
PacBio HiFi/CCS sequencing reads \* | Unaligned BAM | PacBio Sequel II or Revio sequencer run in AAV mode
Vector genome annotation \* | UCSC BED (BED4 or BED12) with "vector" labeled region | Construct design
Vector plasmid sequence \* | Single-record FASTA | Construct design
Packaging plasmids and other sequences | Multi-record FASTA | Process design
Host cell reference genome sequence | Multi-record FASTA | Process design or public database
AAV serotype | FASTA or string label for lookup | Construct design

 \* = Required

## Outputs

### Summary results

- AAV report
  - HTML report: SampleID_AAV_report.html
  - PDF report: SampleID_AAV_report.pdf

- Summary tables
  - SampleID.alignments.tsv
  - SampleID.readsummary.tsv
  - SampleID.sequence-error.tsv
  - SampleID.flipflop.tsv
  - SampleID.Rdata


### Supplementary data files

- Alignment files
  - Mapped reads: SampleID.sort_by_name.sam
  - Tagged reads: SampleID.tagged.bam
  - Refence names: reference_names.tsv

- Read count and classification tables
  - SampleID.nonmatch_stat.csv.gz
  - SampleID.per_read.csv
  - SampleID.summary.csv
  - SampleID.flipflop_assignments.txt (optional)


# Functional units

## Nextflow workflow

The information flow is orchestrated end-to-end as a standard Nextflow workflow, taking the inputs listed above as its parameters and writing its outputs to the specified directory.

The analysis scripts and their dependencies are containerized as a Docker image, which the Nextflow uses as the environment to execute each step (task) of the workflow. The same Docker image can also be run interactively for exploratory analysis or troubleshooting.

## Read mapping

A reference sequence database is constructed from the construct sequence, packaging and other sequences (primarily RepCap and Helper plasmids,  but also allowing other sequences such as a Lambda phage spike-in for normalization), and the host cell genome (e.g. human reference genome if HEK293 producer cells were used). 

AAV sequencing reads are then aligned to these reference sequences using [minimap2](https://github.com/lh3/minimap2) to yield a single file of mapped reads in BAM format.

## Read classification

Each read in the mapped BAM is scanned with a custom Python script to assign it to a source (e.g. AAV, host, packaging, or chimeric). Each AAV-assigned read's alignment (CIGAR string) is then examined to assign it to a "type" and "subtype" following the definitions in the tables above.

The outputs of this step are read alignment metrics in several tabular files in CSV format, a "tagged" BAM with additional metadata attached to reads, and additional subset BAM files with the reads assigned to each type and subtype. The latter files are not used in creating the final summary report, but may be useful for independent analysis with [IGV](https://igv.org/) or custom scripts.

## Flip/Flop configuration analysis

If the AAV serotype is specified and flop/flop analysis is enabled in the workflow, each read in the "tagged" BAM from the previous step is then scanned again to determine the flip/flop configurations of the ITR regions. Local alignment of each AAV read to the given (or built-in, for AAV2) ITR sequences is performed with the Smith-Waterman algorithm implemented in [Parasail](https://github.com/jeffdaily/parasail).

The alignment results from this step are output as a tabular text file in TSV format, as well as subset BAM files for full-length, left-partial, and right-partial vector sequence reads.

## Sequence variants

The [CIGAR string](https://genome.sph.umich.edu/wiki/SAM#What_is_a_CIGAR.3F) of each aligned read is checked for insertion ("I"), deletion ("D"), mismatch ("X"), and gap ("N") positions. These are each counted and summarized in a tabular file ("*.nonmatch_stat.csv.gz"). The counts  and positions of insertions, deletions, and mismatches (i.e. substitutions) are each plotted in the output report. The gap counts and user-specified target gap threshold are used to classify a read as "full-gap", but are not reported separately as sequence variants.

## Report generation

The CSV and TSV files from the above steps are summarized with R code embedded in an Rmarkdown template to generate the final visual report in HTML and PDF formats.
