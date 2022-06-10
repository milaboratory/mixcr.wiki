MiXCR provides a set of powerful downstream analysis features with the ability to export results in tabular format and vector plots with various statistical comparisons.

![Presentation1](https://user-images.githubusercontent.com/3062854/172969621-61fbab21-84f4-4693-8695-86c38be14bb7.png)

## Individual

The are two basic types of postanalysis: individual and overlap. To run individual postanalysis on a set of samples, one can use the following command:

```
mixcr postanalysis individual \
    --metadata metadata.tsv \
    --only-productive \
    --default-downsampling count-reads-auto \
    datasets/*.clns \
    pa/i.pa.json.gz
```

As a result the output directory `pa/` will contain tabular resuluts for:

- Diversity metrics (observed, Chao1, Shannon-Wiener, Normalized Shannon-Wiener index, Gini index, inverse Simpson, Efron-Thisted)
- Biophysical metrics (mean aa/nt length of CDR3, NDN region, added N; CDR3 Strength, Hydrophobicity, Surface, Volume, Charge)
- V- J- Isotype- usage
- combined V-J usage
- CDR3 spectratype
- V-spectratype

Additionally, the downsampling summary will be available in `i.pa.preproc.tsv` file.

One can use different types of downsampling dependending on the upstream analysis. There options are:

- `count-[reads|tag_name]-[type]`: normalize data to the same abundance using multivariate hyperheometric distribution. Normalization can be done using different weight functions:

    * `count-reads-[type]` clonotype frequencies are computed based on read counts
    * `count-tag_name-[type]` (`tag_name` should be replaced with actual tag name) clonotype frequencies are computed based on the count of specified tag

  The `type` can be on of the following:

    * `count-reads-auto` - automatically choose the downsampling value
    * `count-reads-min` - downsample to minimal dataset
    * `count-reads-N` - downsample to the fixed number `N`

- `top-[reads|tag_name]-N`: take top `N` clonotypes where the top is computed based on count of reads (`top-reads-N`) or based on the count of tag (`top-tag_name-N`).

- `cumtop-[reads|tag_name]-P`: take top clonotypes which constitute `P` (`0 < P < 100`) percent of dataset abundance. Clonotype abundance may be computed based on count of reads (`cumtop-reads-P`) or based on the count of tag (`cum-tag_name-P`).


One can also specify the weight function used to compute metrics:
```
mixcr postanalysis individual --default-weight-function count-umi ...
```

Weight function can be one of the following types:

- `none` - for unweighted analysis
- `count-reads` - number of reads
- `count-tag_name` - count of specific tag


To override default values for specific metric one can use standard MiXCR `-O` syntax:
```
mixcr postanalysis individual \
    -Obiophysics.cdrlenaa.weightFunction=none \
    -Odiversity.shannonWiener.downsampling=count-umi-1000 \
    ...
```


One can export vector plots for all computed metrics using `exportPlots` command. This command allows to group data and apply various statisticals tests on it that will be added to plots.

For diversity and biophysic metrics it is possible to export scatter plots, boxplots, violin plots etc. Example:
```
# export diversity metrics
mixcr exportPlots diversity \
    --metadata metadata.tsv \
    --primary-group Tissue \ 
    --method TTest \
    --plot-type "boxplot-dotplot" \
    pa/i.pa.json.gz \
    plots/diversity.pdf

# export biophysics
mixcr exportPlots biophysics \
    --metadata metadata.tsv \
    --primary-group Tissue \ 
    --secondary-group Condition \
    --method TTest \
    --plot-type "boxplot-jitter" \
    pa/i.pa.json.gz \
    plots/biophysics.pdf
```
To see all available options type `mixcr exportPlots help diversity`.

For V- J- usage one can export heatmaps with additional hierarchical clustering performed and visualized with dendrograms:
```
mixcr exportPlots vUsage \
    --metadata metadata.tsv \
    --color-key Tissue \ 
    --color-key Condition \
    pa/i.pa.json.gz \
    plots/vUsage.pdf
```

## Overlap

To run postanalysis on the overlap of samples, one can use the following command:

```
mixcr postanalysis overlap \
    --criteria "CDR3|nt|V|J" \
    --metadata metadata.tsv \
    --only-productive \
    --default-downsampling count-umi-auto \
    -Of2.downsampling=cumtop-reads-80 \
    datasets/*.clns \
    pa/o.pa.json.gz
```

MiXCR will efficiently build overlap dataset and compute various statistical characteristics on it. Examples of overlap criteria:
- `CDR3|aa` - overlap by `CDR3` aa sequence
- `CDR3|aa|V` - overlap by `CDR3` aa sequence and V gene
- `CDR3|nt|V|J` - overlap by `CDR3` nt sequence and V gene and J gene
- `VDJRegion|aa|V|J` - overlap by `VDJRegion` aa sequence and V gene and J gene

Command `explortPlots overlap` is dedicated to export heatmats with dendrograms:
```
mixcr exportPlots overlap \
    --metadata metadata.tsv \
    --color-key x_Tissue \ # add color key on horizontal axis
    --color-key y_Condition \ # add color key on vertical axis
    pa/o.pa.json.gz \
    plots/overlap.pdf
```

MiXCR allows to plot overlap scatter plot for a pair of samples using the following command:
```
mixcr overlapScatterPlot overlap \
    --downsampling count-reads-auto \
    datasets/sample1.clns \
    datasets/sample2.clns \
    plots/overlap_1_2.pdf
```

## Downsampling

A standalone command `downsample` allows to downsample datasets for further manual inspection. NOTE: do not use `mixcr postanalysis` on downsampled datasets, use instead `--default-downsampling` option.

Example:

```
mixcr downsample \
    --downsampling count-umi-auto \
    --out path_to_downsampled_data/ \
    --suffix downsampled \ #suffix to add to each downsampled clns file
    datasets/*.clns
```

See other options with `mixcr help downsample`.


# Overlap browser

Added command `exportClonesOverlap` allowing to efficiently build and export overlap of the arbitrary number of datasets:
```
mixcr exportClonesOverlap \
    --criteria "CDR3|nt|V|J" \
    --only-productive  \
    datasets/*.clns \
    overlap.tsv
```
