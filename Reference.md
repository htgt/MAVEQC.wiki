# Configure File

## Default
The configure file is inst/config.yaml which is loaded as default. Default thresholds in the file are as below.

| Variable | Description | Threshold |
| - | - | - |
| sqc_total | the sample must have more than x total reads | 1000000 | 
| sqc_missing | the missing varaints in the library must be less than x | 0.01 | 
| sqc_low_count | the sequence must have at least x counts | 5 |
| sqc_low_sample_per | above in at least x of the samples | 0.25 |
| sqc_accepted | the sample must have more than x reads after the low count filtering | 1000000 |
| sqc_mapping_per | the sample must have more than x of reads aligned to the library including reference and PAM reads | 0.6 |
| sqc_ref_per | the sample must have less than x of reads aligned to reference sequence | 0.1 |
| sqc_library_per | the sample must have more than x of reads aligned to the library | 0.4 |
| sqc_library_cov | the sample must have more than 100x average coverage | 100 |
| sqc_low_per | the majority of the variants distributed above the x cutoff for the reference samples | 0.00005 |
| sqc_low_lib_per | the majority above defined as > x | 0.7 |
| expqc_padj | DESeq2 padj cutoff < x | 0.05 |
| expqc_lfc_depleted | depleted defined as LFC < x | 0 |
| expqc_lfc_enriched | enriched defined as LFC > x | 0 |
| expqc_top_variants | the top x variants by sorting significance | 500 |
| expqc_lfc_min | LFC change range for plotting >= x | -6 |
| expqc_lfc_max | LFC change range for plotting <= x | 2 |


## Thresholds updates

**Gini Coefficient:**
Column removed.

**Mapping Reads:**
Replaced tick/cross indicators with percentage values for better clarity.

**Library Reads (Screen QC only):**
Thershold is changed to be
- Pass if ≥ 40% :white_check_mark:  
- Flag if 30–40% :white_check_mark: :exclamation:
- Fail if < 30% :x: 

## User Defined

config.yaml can be modified. Using ```create_config``` to create the template of config yaml file, then use ```load_config``` to load the new config file which over-writes those variables.

```
create_config("/path/of/directory")

load_config("/path/of/config/file")
```

# Global Variables


# Functions