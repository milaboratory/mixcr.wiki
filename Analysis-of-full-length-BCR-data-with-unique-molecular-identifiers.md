This guide shows an example application of MiXCR to data with molecular barcodes. It requires basic understanding of MiXCR workflow and parameters.

## Alignment

```
mixcr -V 400 align -f \
    --tag-pattern-name izraelson_et_al_2018 \
    -p kaligner2 -s hs \
    -OvParameters.geneFeatureToAlign=VTranscript \
    -OvParameters.parameters.floatingLeftBound=false \
    -OjParameters.parameters.floatingRightBound=false \
    -OcParameters.parameters.floatingRightBound=false \
    --report align.report \
    data_R1.fastq.gz \
    data_R2.fastq.gz \
    alignments.vdjca
```

- `--tag-pattern-name izraelson_et_al_2018` specifies a pattern name from a built-in collection to match and parse molecular identifiers from the data
- other options are standard, given the sequence architecture

## Correction of barcode sequences

This step runs error correction algorithm for barcode sequences and reorders alignments in the `*.vdjca` file so that alignments with the same `UMI` barcodes are grouped together.

```
mixcr correctAndSortTags -report barcode.correction.report alignments.vdjca alignments.corrected.vdjca
```

## Clonotype assembly

```
mixcr assemble -OassemblingFeatures='VDJRegion' alignments.corrected.vdjca clones.clns
```

this step assembles consensus sequence of `VDJRegion` using UMIs and assembles clonotypes from those consensuses

## Exporting clonotype data with tag related information

```
mixcr exportClones -uniqueTagCount UMI -p full clones.clns clones.clns.txt
```

This will export standard MiXCR tab-delimited file with additional information on the number of unique molecular barcodes each of the clonotypes was captured with.