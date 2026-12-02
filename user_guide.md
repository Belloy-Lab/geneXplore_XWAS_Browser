# geneXplore User Guide

## Overview

geneXplore is an interactive browser for exploring X-chromosome-wide association study (XWAS) results across multiple traits, ancestries, and X-chromosome inactivation modeling strategies. This guide covers how to navigate and use the browser effectively.

---

## 1. Searching

The search bar on the home page accepts:
- **Phenotype name** — e.g. `Alzheimer's disease`
- **Gene name** — e.g. `SLC9A7`. Selecting a gene opens its gene page, where you can overlay phenotypes in a stacked LocusZoom plot (see Section 6).
- **Variant** — e.g. `chrX-46691127-A-C | rs5924530`. Selecting a variant opens its variant page with the PheWAS plot (see Section 7).

![Home page search](docs/images/home_search_example.png)

---

## 2. Phenotypes Table

The phenotypes table lists all available traits in the browser. It can be:
- **Sorted** by any column (e.g. top p-value)
- **Filtered** by category, ancestry, or sex stratum

![Phenotypes table example](docs/images/phenotypes_table_example.png)

---

## 3. Selecting Stratifications

All results in geneXplore are stratified by **ancestry** and **sex modeling approach**. Use the dropdown menus to select your stratum of interest.

### Ancestry
| Value | Description |
|-------|-------------|
| `european` | European ancestry |
| `african` | African ancestry |
| `hispanic` | Hispanic ancestry |
| `east-asian` | East Asian ancestry |
| `south-asian` | South Asian ancestry |
| `cross-ancestry` | Cross-ancestry (multi-ethnic) analysis |

### Sex Modeling Approach
| Value | Description |
|-------|-------------|
| `rXCI` | Random X-chromosome inactivation  |
| `eXCI` | Escape from X-chromosome inactivation — models loci where females express both X chromosomes |
| `female` | Female-only analysis |
| `male` | Male-only analysis |

> Not all stratifications are available for every phenotype — dropdowns will reflect only the strata present for the selected trait.

![Stratification dropdown](docs/images/stratification_dropdown.png)

---

## 4. Manhattan / Miami Plot

The Manhattan plot displays association results across the X chromosome. The Miami plot displays two strata simultaneously (top and bottom panels) for direct visual comparison.

- The horizontal dashed line represents the suggestive significance threshold of **P < 1×10⁻⁵**, chosen to reflect the reduced multiple testing burden of X-chromosome-only analyses
- **Note:** Gene labels are only shown for top variants with **P < 1×10<sup>-5</sup>**, to reduce the number of visualized genes and focus on the most significant associations
- Hovering over a variant displays its chromosome position, alleles, and p-value
- Clicking a variant navigates to its variant page with full association details and locus zoom plots

![Manhattan/Miami plot example](docs/images/miami_plot_example.png)

---

## 5. Downloading Summary Statistics

Summary statistics for any phenotype-stratum combination can be downloaded directly from the browser in the Manhattan/Miami plot page. If you use downloaded summary stats, please cite the source paper by referencing the About tab's 'Pheweb2 Data' section. Downloaded files are tab-delimited txt files and contain the following columns:

| Column | Description |
|--------|-------------|
| `chrom` | Chromosome (X) |
| `pos` | Base pair position (GRCh38/hg38) |
| `ref` | Reference allele |
| `alt` | Alternative allele — this is the effect allele to which `BETA`, `SE`, and `P` refer |
| `rsids` | rsID |
| `nearest_genes` | Nearest gene to position |
| `pval` | Association p-value |
| `beta` | Effect size estimate (log odds ratio for dichotomous traits; regression coefficient for continuous traits) for the `ALT` allele |
| `sebeta` | Standard error of `BETA` |
| `af` | Allele frequency of the `ALT` allele within the specific dataset for that stratum (e.g. female-only AF for female strata) |

![Download example](docs/images/download_example.png)

---

## 6. Top Hits and Gene View

### Top Hits tab

The Top Hits tab lists the top associated variant for every phenotype-stratum combination in the browser. Use the filters at the top (category, phenotype, ancestry/ethnicity, sex/model) to narrow the table, sort by any column (e.g. p-value), and use **Download CSV** to export the filtered table. From the table you can:
- Click a **phenotype** to open its Manhattan/Miami plot page
- Click a **top variant** to open its variant page and PheWAS plot (see Section 7)
- Click a **nearest gene** to open that gene's page

![Top Hits example](docs/images/top_hits_example.png)

### Gene page and stacked LocusZoom plot

The gene page lets you visually explore genetic overlap (pleiotropy) across multiple phenotypes in the region around a gene. There are two ways to reach it:
- Search for a valid gene name on the home page and select the gene from the dropdown
- Click a gene name in the **Nearest Gene(s)** column of the Top Hits tab

On the gene page:
- **Choose phenotypes** — the table lists the phenotypes with associations near the gene (with the top variant's location relative to the gene, or "within the gene", and its p-value). Tick the **LZ plot(s)** checkbox for each phenotype you want to overlay. Use the category, phenotype, ancestry/ethnicity and sex/model filters above the table to find phenotypes of interest.
- **Stacked LocusZoom plot** — the selected phenotypes are shown stacked in the same genomic region below the table, to assess co-localization. Untick a phenotype to remove it.
- **Adjust region** — use the navigation buttons above the plot to move or zoom in and out of the region
- **Tagging variant** — select a lead variant to anchor the regional view
- **LD population** — choose the reference population used to calculate linkage disequilibrium (LD)
- **Download** — save the plot as PNG or SVG, or use **Download CSV** for the table

![Gene page example](docs/images/gene_page_example.png)

---

## 7. Variant Page and PheWAS Plot

The variant page displays a PheWAS (Phenome-Wide Association Study) plot: association results for a single variant across all phenotypes in the browser. This is useful for assessing the pleiotropic effects of a variant of interest across traits and disease categories. There are two ways to reach it:
- Search for a variant on the home page (by chromosome position or rsID) and select it
- Click a variant in the **Top Hits** tab

On the variant page:
- Each selected stratum (e.g. European, Male and European, Female) is shown as its own panel, with phenotypes grouped by category along the x-axis and association strength on the y-axis
- Use the dropdowns to **choose categories** and **choose strata**, or tick **Show All Stratifications** to display every available stratum
- Use **Download CSV** to download the variant's associations across all traits and stratifications

![PheWAS plot example](docs/images/phewas_plot_example.png)

---

## 8. Contact and Data Submission

If you would like to have your XWAS summary statistics included in geneXplore, please contact us at **noahc@wustl.edu** or **belloy@wustl.edu**. Summary statistics must be X-chromosome-only and aligned to GRCh38.

