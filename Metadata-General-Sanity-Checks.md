**Validation Script**|**Validation Rule**|**Note**
:-----:|:-----:|:-----:
c110\_rg\_id\_uniqueness|Each `read_group` has an unique `submitter_read_group_id` value| 
c120\_permissible\_char\_in\_rg\_id|`submitter_read_group_id` must conform to regex:`^[a-zA-Z0-9\\-_:\\.]+$`| 
c130\_one\_sample|metadata payload contains only one sample| 
c140\_platform\_unit\_uniqueness|Each `read_group` has an unique `platform_unit` value| 
c150\_rg\_count\_match|The number of `read_groups` equals `read_group_count`| 
c160\_file\_r1\_r2\_check|Per `read_group` record has a value `is_paired_end`<br />If `is_paired_end==True`: `file_r1` and `file_r2` must be  populated<br />If `is_paired_end==True`: only `file_r1` must be  populated| 
c170\_fq\_uniqueness\_in\_rgs|each `FASTQ` file type provided is uniquely named| 
c180\_file\_uniqueness|Each entry in `files` section is uniquely named| 
c190\_no\_extra\_files|Each entry in the `files` section is mentioned in `read_groups` section and no additional files exist| 
c200\_rg\_id\_in\_bam\_uniqueness|Each `read_group` has an unique `read_group_id_in_bam` value| 
c210\_no\_path\_in\_filename|Each `files` consists of only basename and no path| 
c220\_no\_rg\_id\_in\_bam\_for\_fq|When `read_group_id_in_bam` is not populated,`read_group` consist of FASTQ files| 
c230\_files\_info\_data\_category|Verifies each entry of `files` has: `'info':{'data_category': 'Sequencing_Reads'}`| 
c240\_submitter\_rg\_id\_collide\_with\_rg\_id\_in\_bam|When a `read_group`'s `read_group_id_in_bam` is not provided, the corresponding `submitter_read_group_id` does not match other `read_group_id_bam`s within the BAM file| 
c250\_file\_data\_type|Each entry of `files` contains `'dataType':'Submitted Reads'`| 
c260\_filename\_pattern|`files` are appropriately typed and conforms to the following regex `^[A-Za-z0-9]{1}[A-Za-z0-9_\.\-]*\.(bam\|fq\.gz\|fastq\.gz\|fq\.bz2\|fastq\.bz2)$`| 