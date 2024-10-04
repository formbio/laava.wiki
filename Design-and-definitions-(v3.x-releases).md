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


## Reference labels

Table: Reference label definitions.

Reference Label    |Definition
:-----------------:|----------------------------------------------------
vector             |Read originates from the vector plasmid.
repcap             |Read originates from the RepCap plasmid. The Rep gene encodes four proteins (Rep78, Rep68, Rep52, and Rep40), which are required for viral genome replication and packaging, while Cap expression gives rise to the viral capsid proteins (VP; VP1/VP2/VP3), which form the outer capsid shell that protects the viral genome, as well as being actively involved in cell binding and internalization.
helper             |Read originates from the helper plasmid. In addition to Rep and Cap, AAV requires a helper plasmid containing genes from adenovirus. These genes (E4, E2a and VA) mediate AAV replication.
host               |Read originates from the host genome that is given (e.g. hg38, CHM13).
chimeric-vector    |One part of the read aligns to the vector plasmid, while another part of the same read aligns to a different reference sequence.
chimeric-nonvector |The read consists of fragments that align to two or more different reference sequences, neither of which is the vector plasmid.


## Assigned types

Assigned Type|Definition
:-----------:|----------------------------------------------------
ssAAV        |Single-stranded AAV vector genome where the resulting DNA template is expected to be single-stranded, as opposed to self-complementary. A sequencing read is inferred as ssAAV if it has a single alignment to the vector plasmid’s ITR-to-ITR payload region and no complementary supplemental alignment.
scAAV        |Self-complementary AAV vector genome where one half of the payload region is a reverse complement of the other, resulting in an intramolecular double-stranded DNA template. A sequencing read is inferred as scAAV if it aligns to the payload region in both forward (+) and reverse (-) read directions.
backbone     |Read aligns to the vector plasmid sequence but fully outside of the annotated ITR-to-ITR region, indicating that the sequence fragment originated solely from the plasmid backbone.
other-vector |Read consists of a fragment mapping to the vector but with characteristics other than those listed above.


## AAV subtypes

These subtypes are defined for a single-stranded AAV input vector, i.e. when the workflow is run with ``vector_type = ss``:

Assigned Type|Assigned Subtype|Definition
:-----------:|:--------------:|------------------------------------------------
ssAAV        |full            |Read aligns to a fragment of the vector originating from the left (upstream) ITR and ending at the right (downstream) ITR of the vector.
ssAAV        |full-gap        |Read aligns to the vector ITR-to-ITR region, as with “full”, but with a significant number of gaps in the alignment between the ITRs.
ssAAV        |read-through    |Read aligns to a fragment including the vector as well as plasmid backbone sequence. May imply read-through beyond the right ITR, or reverse packaging if the alignment is to only the left ITR and backbone.
ssAAV        |partial         |Read aligns to a fragment of the vector originating from within the ITR sequences.
ssAAV        |left-partial    |Read aligns to a fragment of the vector originating from the left (upstream) ITR of the vector while not covering the right ITR.
ssAAV        |right-partial   |Read aligns to a fragment of the vector originating from the right (downstream) ITR of the vector while not covering the left ITR.
ssAAV        |left-snapback   |Read consists of a double-stranded, sub-genomic fragment including only the left ITR and aligned symmetrically to the (+) and (-) strands.
ssAAV        |right-snapback  |Read consists of a double-stranded, sub-genomic fragment including only the right ITR and aligned symmetrically to the (+) and (-) strands.
other-vector |snapback        |Read aligns to a double-stranded fragment in both (+) and (-) strands, but does not include either ITR.
other-vector |unresolved-dimer|Read aligns to a double-stranded fragment covering the full ITR-to-ITR region in both (+) and (-) strands. A dimer in ssAAV context, twice the size of a ssAAVV-full vector genome.
other-vector |tandem          |Read has two or more overlapping alignments on the same strand, but none on the reverse strand, indicating tandem duplication of the same region.
other-vector |complex         |Read aligns to a double-stranded fragment with asymmetrical and/or multiple alignments on the (+) and (-) strands.
other-vector |unclassified    |Read alignment does not match any of the above orientations.


These subtypes are defined for a self-complementary AAV input vector, i.e. when the workflow is run with ``vector_type = sc``:

Assigned Type|Assigned Subtype|Definition
:-----------:|:--------------:|------------------------------------------------
scAAV        |full            |Read aligns to a fragment of the vector originating from the left (upstream) ITR and ending at the right (downstream) ITR of the vector.
scAAV        |full-gap        |Read aligns to the vector ITR-to-ITR region, as with “full”, but with a significant number of gaps in the alignment between the ITRs.
scAAV        |read-through    |Read aligns to a fragment including the vector as well as plasmid backbone sequence. May imply read-through beyond the right ITR, or reverse packaging if the alignment is to only the left ITR and backbone.
scAAV        |partial         |Read aligns to a fragment of the vector originating from within the ITR sequences.
scAAV        |itr-partial     |Read aligns only to a single-stranded fragment of the vector originating from the left ITR while not covering the right ITR.
scAAV        |snapback        |Read consists of a double-stranded, sub-genomic fragment including only the left ITR and read alignments in both (+) and (-) strands.
other-vector |tandem          |Read has two or more overlapping alignments on the same strand, but none on the reverse strand, indicating tandem duplication of the same region.
other-vector |complex         |Read aligns to a double-stranded fragment with asymmetrical and/or multiple alignments on the (+) and (-) strands.
other-vector |unclassified    |Read alignment does not match any of the above orientations.


## Flip/Flop configurations

Term|Definition
---:|----------------
Flip/Flop|One ITR is formed by two palindromic arms, called B–B' and C–C', embedded in a larger one, A–A'. The order of these palindromic sequences defines the flip or flop orientation of the ITR. ([Read more](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5655423/))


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

The tabular (TSV) files from the above steps are summarized with R code embedded in an Rmarkdown template to generate the final visual report in HTML and PDF formats.


# Interfaces

LAAVA is primarily run as a Nextflow workflow, given a fixed set of inputs to produce outputs as both consolidated summary reports and a number of supplementary data files.

## Inputs

Description | Format | Expected source
------------|--------|-----------------
PacBio HiFi/CCS sequencing reads \* | Unaligned BAM or FASTQ | PacBio Sequel II or Revio sequencer run in AAV mode
Vector genome annotation \* | UCSC BED (BED4 or BED12) with labeled ITRs or "vector" region | Construct design
Vector plasmid sequence \* | Single-record FASTA | Construct design
Packaging plasmids and other sequences | Multi-record FASTA | Process design
Host cell reference genome sequence | Multi-record FASTA | Process design or public database
ITR flip/flop sequences | FASTA | Construct design and AAV ITR serotype

 \* = Required


Labels used to guide the handling of the input files above:


- ITR labels used in the vector annotation BED file: `itr_label_1`, `itr_label_2`
    - These are case-sensitive and must match exactly.
    - The order does not matter: LAAVA will check for the presence of both labels in the
      annotation BED file, and treat the first match as the left (5') ITR and the second
      as the right (3') ITR. If the annotation uses the same label for both, e.g. 'ITR',
      you only need to specify `itr_label_1` as 'ITR', and that label will correctly match
      both ITR regions in the annotation BED.
    - If both fields are left blank, LAAVA will fall back to the legacy mode of looking
      for a region labeled "vector" instead.
- Sequence IDs used in the packaging FASTA file: `repcap_name`, `helper_name`, `lambda_name`
    - These are case-sensitive and must match exactly.
    - If not specified, the reference sequence IDs in the packaging FASTA file will be
      counted and reported with their original names. If specified but not found in the
      packaging FASTA file, LAAVA will raise an error.
    - If `repcap_name` is specified and found in the packaging FASTA, certain plots
      related to RepCap read alignments will be included in the output report.
- ITR AAV Serotype name (`flipflop_name`)
    - Selects a set of built-in ITR sequences for flip/flop analysis. Currently, the
      only built-in set of ITR sequences is for the AAV2 serotype.
    - Specifying 'AAV2' here is equivalent to providing the same sequences as a FASTA
      file via the "ITR flip/flop sequences" input field above.

Parameters used for read classification:

- Vector type
  - Whether the vector construct is designed to be single-stranded AAV (ssAAV),
    self-complementary AAV (scAAV), or unknown/unspecified, in which case the pipeline will guess based on the fraction of reads aligned to the vector contig that have exactly one alignment.
- Thresholds for "full" read classification
    - Target gap threshold
    - Max allowed outside vector
    - Max allowed missing flanking


## Outputs

### Summary results

- AAV report
  - HTML report: SampleID_AAV_report.html
  - PDF report: SampleID_AAV_report.pdf


### Supplementary data files

- Alignment files
  - Mapped reads: SampleID.sort_by_name.sam
  - Tagged reads: SampleID.tagged.bam
  - Reference names: SampleID.reference_names.tsv

### Summary tables

The processing steps after alignment generate tabular results as tab-separated text files (TSV). The larger files, aside from the metadata TSV, are also compressed with gzip. These files are used to generate the final visual report (HTML/PDF).

The schema for each of these TSVs is described below.

#### Sample metadata (``SampleID.metadata.tsv``)

| Column name         | Data type   | Example value         |
|:--------------------|:------------|:----------------------|
| sample_unique_id    | string      | sc.subsample005       |
| sample_display_name | string      | sc                    |
| sequencing_run_id   | string      | m54119U_210730_213233 |


#### Alignment metrics (``SampleID.alignments.tsv.gz``)


| Column name        | Data type   | Example value                  |
|:-------------------|:------------|:-------------------------------|
| sample_unique_id   | string      | sc.subsample005                |
| read_id            | string      | m54119U_210730_213233/1728/ccs |
| read_len           | int64       | 4091                           |
| is_mapped          | string      | Y                              |
| is_supp            | string      | N                              |
| map_name           | string      | dsCB-GFP                       |
| map_start0         | int64       | 661                            |
| map_end1           | int64       | 2741                           |
| map_strand         | string      | +                              |
| map_len            | int64       | 2080                           |
| map_iden           | float64     | 0.9999931083                   |
| map_label          | string      | vector                         |
| map_target_overlap | string      | full                           |

#### Read classification (``SampleID.per_read.tsv.gz``)


test/build/sc.per_read.tsv.gz
-----------------------------
| Column name         | Data type   | Example value                  |
|:--------------------|:------------|:-------------------------------|
| read_id             | string      | m54119U_210730_213233/1728/ccs |
| has_primary         | string      | Y                              |
| has_supp            | string      | Y                              |
| assigned_type       | string      | scAAV                          |
| assigned_subtype    | string      | full                           |
| effective_count     | int64       | 1                              |
| reference_label     | string      | vector                         |
| read_target_overlap | string      | full                           |

#### Sequence variants (``SampleID.nonmatch.tsv.gz``)


test/build/sc.nonmatch.tsv.gz
-----------------------------
| Column name   | Data type   | Example value                  |
|:--------------|:------------|:-------------------------------|
| read_id       | string      | m54119U_210730_213233/1728/ccs |
| pos0          | int64       | 670                            |
| type          | string      | I                              |
| type_len      | int64       | 1                              |

#### Flip/flop configurations (``SampleID.flipflop.tsv.gz``, optional)

| Column name   | Data type   | Example value                      |
|:--------------|:------------|:-----------------------------------|
| name          | string      | m64011_220616_211638/67481/ccs/rev |
| type          | string      | ssAAV                              |
| subtype       | string      | left-partial                       |
| start         | int64       | 38                                 |
| end           | int64       | 1517                               |
| leftITR       | string      | unclassified                       |
| rightITR      | string      | unclassified                       |




