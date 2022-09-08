**Validation Script**|**Validation Rule**|**Note**
:-----|:-----|:-----
[c608\_bam\_sanity](https://github.com/icgc-argo/seq-tools/blob/main/seq_tools/validation/c608_bam_sanity.py)|Verifies `files` follow BAM file format standards| 
[c609\_fastq\_sanity](https://github.com/icgc-argo/seq-tools/blob/main/seq_tools/validation/c609_fastq_sanity.py)|Verifies provided FASTQ `files` follow FASTQ file format standards| 
[c610\_rg\_id\_in\_bam](https://github.com/icgc-argo/seq-tools/blob/main/seq_tools/validation/c610_rg_id_in_bam.py)|`ID`s in BAM header exist, are unique and conform to the following regex: `^[0-9a-zA-Z-_:\'\.\+]+$`| 
[c640\_one\_sm\_in\_bam\_header](https://github.com/icgc-argo/seq-tools/blob/main/seq_tools/validation/c640_one_sm_in_bam_header.py)|Only a single `SM` entry exists in BAM header| 
