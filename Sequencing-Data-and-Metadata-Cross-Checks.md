**Validation Script**|**Validation Rule**|**Note**
:-----:|:-----:|:-----:
c610\_rg\_id\_in\_bam|`ID`s in BAM header exist, are unique and conform to the following regex| 
c620\_submitter\_read\_group\_id\_match|Provided `submitter_read_group_id` matches `ID` found in BAM header when `read_group_id_in_bam` not provided.| 
c630\_rg\_id\_in\_bam\_match|`read_group_id_in_bam` matches `ID` found in BAM header| 
c640\_one\_sm\_in\_bam\_header|Only a single `SM` entry exists in BAM header| 
c650\_sm\_in\_bam\_matches\_metadata|`submitterSampleId` matches `SM` entry in BAM header.| 
c660\_metadata\_in\_bam\_rg\_header|The following BAM header fields match metadata payload fields:<Br>`BC`:`sample_barcode`<Br>`CN`:`sequencing_center`<Br>`DT`:`sequencing_date`<Br>`LB`:`library_name`<Br>`PI`:`insert_size`<Br>`PL`:`platform`<Br>`PM`:`platform_model`<Br>`PU`:`platform_unit`<Br>A warning will produced if differences are detected and info in metadata payload will be prioritized downstream| 
c670\_rg\_is\_paired\_in\_bam| Per `read_group`, verifies provided `is_paired_end` is concordant with status in BAM files| 
c680\_repeated\_read\_names\_per\_group\_in\_bam|Per first 500,000 entries in BAM, verifies `read_name` is not duplicated nor exists in another `read_group` within the same BAM| 