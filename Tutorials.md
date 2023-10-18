# Import Files

All the files should be in the same directory including library dependent counts, library independent counts, valiant meta csv, vep annotation and the sample sheet.

```
library(MAVEQC)

sge_objs <- import_sge_files("/path/to/input/directory", "sample_sheet.tsv")
```

# Plasmid QC

## QC 1: Sample QC

```
output_dir <- "/path/to/output/directory"

samqc <- create_sampleqc_object(sge_objs)
samqc <- run_sample_qc(samqc, "plasmid")

qcplot_samqc_all(samqc, qc_type = "plasmid", plot_dir = output_dir)
qcout_samqc_all(samqc, qc_type = "plasmid", out_dir = output_dir)
```

## Report
This creates a html report concatenating all the results including figures and tables. Please make sure you have generated all the figures and tables, otherwise the report may be incomplete.

```
create_qc_reports("/path/to/sample/sheet", "plasmid", output_dir)
```