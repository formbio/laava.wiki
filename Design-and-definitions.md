# Overview

This workflow characterizes the identity, purity, and heterogeneity of recombinant adeno-associated virus (rAAV) products by analysis of PacBio long-read sequencing data. Sequencing read alignments are used to identify full-length sequences, potential contaminants such as truncated reads and chimeras, and small sequence variants (substitutions, insertions, and deletions), and generate a visual report of each sample’s alignment-based characteristics along with supporting data files.

For DNA library preparation prior to sequencing, see:
* [Procedure & checklist - Preparing multiplexed AAV SMRTbell libraries using SMRTbell prep kit 3.0](https://www.pacb.com/wp-content/uploads/Procedure-checklist-Preparing-multiplexed-AAV-SMRTbell-libraries-using-SMRTbell-prep-kit-3.0.pdf)

For a discussion of the workflow's internal steps, see:
* [Tutorial: Analyzing AAV Data](https://github.com/Magdoll/AAV/wiki/Tutorial:-Analyzing-AAV-Data#4-aav-classification)

# Definitions
Term|Definition
---:|----------------
Flip/Flop|One ITR is formed by two palindromic arms, called B–B' and C–C', embedded in a larger one, A–A'. The order of these palindromic sequences defines the flip or flop orientation of the ITR. ([Read more](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5655423/))


## AAV types

Assigned Type|Definition
------------:|----------------------------------------------------
scAAV        |Self-complementary AAV where one half of the payload region is a reverse complement of the other, resulting in an intra-molecular double-stranded DNA template. A sequencing read is inferred as scAAV if it has both a primary and supplementary alignment to the vector genome.
ssAAV        |AAV where the resulting DNA template is expected to be single-stranded, as opposed to self-complementary. A sequencing read is inferred as ssAAV if it has a single alignment to the AAV genome and no complementary secondary alignment.
other        |Read consists of a fragment mapping to the vector but with unexpected polarities (e.g. +,-,- or +,+,+) and cannot be well-defined at the moment. This means that the algorithm was not able to distinguish the read either as ssAAV or scAAV by the definitions above. Usually this means there are multiple supplementary alignments on the vector region and/or it’s a weird molecule.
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
vector+backbone |Read aligns to a fragment including the vector as well as plasmid backbone sequence.
backbone        |Read aligns to a fragment originating solely from the plasmid backbone sequence.
snapback        |Read consists of a double-stranded, sub-genomic fragment including only one ITR and read alignments in both (+) and (-) polarities. (ssAAV only)

