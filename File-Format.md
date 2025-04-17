# Sample Sheet

| sample_name | replicate | condition | ref_time_point | library_independent_count | library_dependent_count | valiant_meta | vep_anno | adapt5 | adapt3 | per_r1_adaptor | per_r2_adaptor | library_name | library_type|
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| sample1 | R1 | Day4 | Day4 | s1.allcounts.tsv.gz | s1.libcounts.tsv.gz | meta.csv.gz | meta_consequences.tsv.gz | CTGACTGGCACCTCTTCCCCCAGGA | CCCCGACCCCTCCCCAGCGTGAATG | 0.21 | 0.10 | libA | screen |
| sample2 | R2 | Day4 | Day4 |s2.allcounts.tsv.gz | s2.libcounts.tsv.gz | meta.csv.gz | meta_consequences.tsv.gz | CTGACTGGCACCTCTTCCCCCAGGA | CCCCGACCCCTCCCCAGCGTGAATG | 0.11 | 0.02 | libA | screen |
| sample3 | R3 | Day4 | Day4 |s3.allcounts.tsv.gz | s3.libcounts.tsv.gz | meta.csv.gz | meta_consequences.tsv.gz | CTGACTGGCACCTCTTCCCCCAGGA | CCCCGACCCCTCCCCAGCGTGAATG | 0.01 | 0.18 | libA | screen |
| sample4 | R1 | Day7 | Day4 | s4.allcounts.tsv.gz | s4.libcounts.tsv.gz | meta.csv.gz | meta_consequences.tsv.gz | CTGACTGGCACCTCTTCCCCCAGGA | CCCCGACCCCTCCCCAGCGTGAATG | 0.21 | 0.10 | libA | screen |
| sample5 | R2 | Day7 | Day4 |s5.allcounts.tsv.gz | s5.libcounts.tsv.gz | meta.csv.gz | meta_consequences.tsv.gz | CTGACTGGCACCTCTTCCCCCAGGA | CCCCGACCCCTCCCCAGCGTGAATG | 0.11 | 0.02 | libA | screen |
| sample6 | R3 | Day7 | Day4 |s6.allcounts.tsv.gz | s6.libcounts.tsv.gz | meta.csv.gz | meta_consequences.tsv.gz | CTGACTGGCACCTCTTCCCCCAGGA | CCCCGACCCCTCCCCAGCGTGAATG | 0.01 | 0.18 | libA | screen |

* please use the same headers in the example
* **replicate**, **condition** and **ref_time_point** are optional, but required for screen qc
* **adapt5** and **adapt3** are optional, please leave them blank if you don't have them, but required for reads with primers
* **vep_anno**, **library_name** and **library_type** are not necessary, leave them blank if not available

# Library Dependent Counts

| ID | NAME | SEQUENCE | LENGTH | COUNT | UNIQUE | SAMPLE |
| - | - | - | - | - | - | - |
| id1 | name1 | ACTTTTCT | 276 | 32 | 1 | sample1 | 
| id2 | name2 | ATCTTTCT | 275 | 132 | 0 | sample1 | 
| id3 | name3 | ATTCTTCT | 275 | 2 | 1 | sample1 | 

* please use the same headers in the example
* please make sure library dependent sequences match with valiant meta file
* please refer to [pyQUEST](https://github.com/cancerit/pyQUEST#library-dependent-counts)

# Library Independent Counts
| SEQUENCE | LENGTH | COUNT |
| - | - | - |
| ACTTTTCT | 276 | 32 | 
| ATCTTTCT | 275 | 132 | 
| ATTCTTCT | 275 | 2 | 

* please use the same headers in the example
* please refer to [pyQUEST](https://github.com/cancerit/pyQUEST#library-independent-counts)

# Valiant Meta File

* Please use the VaLiAnT output file, refer to [VaLiAnT](https://github.com/cancerit/VaLiAnt)

# Vep Annotation File

* Please use one to one mapping file