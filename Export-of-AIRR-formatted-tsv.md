MiXCR allows to export AIRR formatted tsv file from either alignments (`.vdjca`) or assembled clones (`.clns`/`.clna`) using the following command:

```
mixcr exportAirr --imgt-gaps in.[vdjca|clns|clna] out.tsv
```

Drop `--imgt-gaps` option to export without IMGT gaps.

For downstream analysis by tools from e.g. Immcantation framework pipeline one also should prepare gapped reference using the latest version of [`repseqio`](https://github.com/repseqio/repseqio) software:

```
# from built-in MiXCR reference
repseqio fasta --imgt --species hs -g VRegion default vregion_gapped.fasta

# from IMGT reference
repseqio fasta --imgt --species hs -g 'VRegion' imgt.202209-1.sv7.json.gz vregion_gapped.fasta
```