**Validation Script**|**Validation Rule**|**Note**
:-----:|:-----:|:-----:
[c608\_bam\_sanity](https://github.com/icgc-argo/seq-tools/blob/main/seq_tools/validation/c608_bam_sanity.py)|Verifies `files` follow BAM file format standards| 
[c609\_fastq\_sanity](https://github.com/icgc-argo/seq-tools/blob/main/seq_tools/validation/c609_fastq_sanity.py)|Verifies provided FASTQ `files` follow FASTQ file format standards| 
[c681\_fileSize\_match](https://github.com/icgc-argo/seq-tools/blob/main/seq_tools/validation/c681_fileSize_match.py)|Each entry in `files`'s `size` (bytes) matches size in metadata payload| 
[c683\_fileMd5sum\_match](https://github.com/icgc-argo/seq-tools/blob/main/seq_tools/validation/c683_fileMd5sum_match.py)|Each entry in `files`'s `Md5sum` matches Md5 in metadata payload| 