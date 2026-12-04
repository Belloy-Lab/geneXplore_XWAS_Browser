# GWAS Catalog sex field metadata
 
## Source
`sumstats-export-sexfield.xlsx` was shared by the GWAS Catalog support team and is redistributed here with their permission. The file was created for analyses discussed in Marx, V. Integrating sex as a biological variable into one's science. *Nat. Methods* 23, 2123–2127 (2026). A second sheet in the original file was removed; the study accession data are unchanged.
 
## Use in geneXplore
We used this file for Method B of our GWAS Catalog search (see the geneXplore Supplementary Methods): identifying study accessions (GCSTs) with sex-stratified summary statistics through `F` or `M` flags in the GWAS Catalog sex field.
 
## Contents
175,088 study accessions.
 
| Column | Description |
|---|---|
| `accession` | GWAS Catalog study accession (GCST) |
| `summaryStatisticsFile` | Summary statistics file name |
| `cohort` | Cohort(s), where reported |
| `sex` | Sex field: `F`, `M`, `combined`, `NR` or blank |
| `pmids[0]` | PubMed ID |
 
## Note on the sex field
The sex field is only mandatory for summary statistics submissions and may not be populated for older studies. For this reason, we also searched sex terms in the sample descriptions (Method A). Sex field information is also provided in the metadata YAML files that accompany summary statistics on the GWAS Catalog FTP site.
 
## Terms of use
This file is made available under the [EMBL-EBI terms of use](https://www.ebi.ac.uk/about/terms-of-use/). It is not covered by this repository's MIT License.
