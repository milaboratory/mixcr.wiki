This guide shows an example application of MiXCR to raw 10X single-cell data. It requires basic understanding of MiXCR workflow and parameters.

## Alignment

```
mixcr align \
    --tag-pattern '^(CELL:N{16})(UMI:N{10})\^(R2:*)' \
    -p rna-seq -s hs \
    -OvParameters.geneFeatureToAlign=VTranscriptWithP \
    -OvParameters.parameters.floatingLeftBound=false \
    -OjParameters.parameters.floatingRightBound=false \
    -OcParameters.parameters.floatingRightBound=false \
    -OallowPartialAlignments=true \
    -OallowNoCDR3PartAlignments=true \
    --report align.report \
    10k_PBMC_5pv2_nextgem_Chromium_X_vdj_b_1_S6_L{{n}}_R1_001.fastq.gz \
    10k_PBMC_5pv2_nextgem_Chromium_X_vdj_b_1_S6_L{{n}}_R2_001.fastq.gz \
    alignments.vdjca
```

- if input file was split by lanes on the bcl2fastq step, mixcr can combine multiple files using `{{n}}` pattern symbol in the file names. Given the example above MiXCR will match files with names `10k_PBMC_5pv2_nextgem_Chromium_X_vdj_b_1_S6_L001_R1_001.fastq.gz`, `10k_PBMC_5pv2_nextgem_Chromium_X_vdj_b_1_S6_L002_R1_001.fastq.gz`, etc.. and properly align corresponding mate-pair read files against each other
- `--tag-pattern '^(CELL:N{16})(UMI:N{10}) \ ^(R1:*)'` - this option defines a pattern in a regexp-like language that is used to match and extract tag sequences from the data. Group names (read as capture groups in regexp) are used to determine the tag nature:
  - groups starting from `CELL` in their names will be treated as cell barcodes
  - groups starting from `UMI` or `MI` in their names will be treated as molecular barcodes
  - pattern must have at least one capturing group with name `R[1-9]` defining a payload sequence of the read; correct placement of `R` capturing groups may help to automatically trim adapter sequences
  - all other capturing groups will be ignored
  - sequences outside the `R` groups will also be ignored
- `-OallowPartialAlignments=true` and `-OallowNoCDR3PartAlignments=true` are required to turn off filters of only CDR3-related-reads and pass all reads, including those covering only V or J regions, into further analysis. Such behaviour is required by the nature of 10X data, which derives from the enzymatically fragmented barcoded cDNA library (see 10X datasheets / docs for details). 
- other options are standard, given the sequence architecture

## Correction of barcode sequences

This step runs error correction algorithm for barcode sequences and reorders alignments in the `*.vdjca` file so that alignments with the same `CELL` and `UMI` barcodes are grouped together. 

```
mixcr correctAndSortTags -report barcode.correction.report alignments.vdjca alignments.corrected.vdjca
```

## Partial assembly of CDR3 sequences from halves

```
mixcr assemblePartial alignments.corrected.vdjca alignments.partial.assemble.vdjca
```

## Clonotype assembly

```
mixcr assemble  -a alignments.partial.assemble.vdjca clones.clna
```

this step assembles clonotypes by CDR3 and collects all related alignments for each of the assembled clonotypes (using UMIs and Cell barcodes)

## Assembly of full length sequence

```
mixcr assembleContigs clones.clna clones.clns
```

this step uses all the alignments assigned for clonotypes to assemble longest possible contig sequences using alignment-guided algorithm

## Exporting clonotype data with tag related information

```
mixcr exportClones --split-by-tag CELL -tag CELL -uniqueTagCount UMI -p full clones.clns clones.clns.txt
```

Here each of the clonotypes is split into a separate entry by a set of CELL tags it was captured with (`--split-by-tag CELL`), the sequence of each CELL barcode is printed in a corresponding column (`-tag CELL`) along with the number of unique UMIs for this clonotype in this CELL (`-uniqueTagCount UMI`)
