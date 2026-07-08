# Significant Genes in COVID-19 Severe Cases

A weighted gene co-expression network analysis (**WGCNA**) of bulk RNA-seq data
that identifies gene modules — and the individual genes within them — whose
expression is significantly associated with COVID-19 disease state and severity.

## Question

Which genes, or clusters of co-expressed genes, are associated with severe
COVID-19 cases?

## Data

- **Dataset:** [GSE152418](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE152418)
  (Arunachalam *et al.*, bulk RNA-seq of PBMCs across COVID-19 severities).
- **Counts:** `GSE152418_p20047_Study1_RawCounts.txt` (ENSEMBL gene IDs x samples).
- **Sample metadata:** fetched at runtime from GEO via `GEOquery::getGEO`.

## Method (`CASE1.Rmd`)

1. Load raw counts and join with GEO sample metadata.
2. Quality control with `WGCNA::goodSamplesGenes`; drop outlier genes and a
   small number of outlier samples (via hierarchical clustering).
3. Filter low-count genes and normalise with `DESeq2::vst`.
4. Pick a soft-thresholding power from the scale-free-topology fit.
5. Build the co-expression network and detect modules with
   `blockwiseModules` (seeded for reproducibility).
6. Correlate module eigengenes with the clinical traits
   (disease state + binarized severity) and visualise with `CorLevelPlot`.
7. Report the genes in the trait-associated module and the top genes by
   gene-significance for `Severe vs all`.

## Files

| File | Purpose |
|------|---------|
| `CASE1.Rmd` | The full analysis notebook |
| `CASE1.html` | Rendered report |
| `GSE152418_p20047_Study1_RawCounts.txt` | Raw count matrix |
| `Tria1_data.RData` | Saved workspace from a run |
| `renv.lock`, `renv/`, `.Rprofile` | Pinned R package environment (renv) |
| `WGCNA.Rproj` | RStudio project |

## Reproduce

Requires R 4.4.x (see `renv.lock`). Package versions — including the Bioconductor
packages and the GitHub-only `CorLevelPlot` — are pinned via renv.

```r
# from the project root, in R
install.packages("renv")   # if not already installed
renv::restore()            # installs the exact pinned package versions

rmarkdown::render("CASE1.Rmd")
```

The rendered `CASE1.html` contains the plots, module-trait heatmap, and the
gene lists.

## Notes

- Several metadata column selections in `CASE1.Rmd` are positional and tuned to
  the current GSE152418 layout; they are commented where they occur.
- `blockwiseModules` uses `randomSeed = 1234`, but module counts can still vary
  with package versions; the trait/module plot axes are derived dynamically so
  this does not break the report.
