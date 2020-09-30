## **Read mapping and variant discovery**

In this session of our hands on practice, we will learn about basic steps of Next Generation Sequencing Data Analysis. 

--------------------------------------------------------------------

**BEFORE STARTING**

--------------------------------------------------------------------


**Connect to the server:**

`ssh -p 2222 YOURUSERNAME@46.221.3.123`

* "YOURUSERNAME" is user1, user2, user3... etc

--------------------------------------------------------------------
**1- Check the working directory:**

`pwd`

_**/home/userX**_

--------------------------------------------------------------------

**2-Sequencing data files: Find the fastq files in the server and copy them to your home directory**

* Low coverage genome sequencing reads from an individual from Toscani, Italy from 1000 Genomes Project. (A subset of reads, not full data) 

* For more information: https://www.internationalgenome.org/data-portal/sample/NA20505 

* Read files: mysample_1.fastq and mysample_2.fastq

* Find the location of the files in server, and copy them to your home directory:

`ls /home/data/`

_**/home/data/mysample_1.fastq**_

_**/home/data/mysample_2.fastq**_

* Check the size of the files:

`ls -lthr /home/data/`

_**-rw-r--r-- 1 gulsah users **96M** Sep 25 11:20 mysample_1.fastq**_

_**-rw-r--r-- 1 gulsah users **96M** Sep 30 08:50 mysample_2.fastq**_

* Copy the files to your home directory:

`cp /home/data/*.fastq ./`

*List the files in your home directory:

` ls`

_**mysample_1.fastq**_

_**mysample_2.fastq**_

--------------------------------------------------------------------

**3- Reference Genome: Find the reference genome sequence in the server and copy it to your home directory**

* In this course, we will map our sequencing reads to a subset of human reference genome (chromosome 22) version hg19.

* Find the location of the reference genome file in the server, and copy it to your home directory:


`ls /home/reference_genome`

_**hs37d5_chr22.fa**_

`cp /home/reference_genome/hs37d5_chr22.fa ./`

`ls`

_**mysample_1.fastq**_

_**mysample_2.fastq**_

_**hs37d5_chr22.fa**_


--------------------------------------------------------------------

**Until this part, we checked our sequencing data files, and the reference genome file. Now, we start NGS data analysis:**

--------------------------------------------------------------------

**NGS DATA ANALYSIS**

--------------------------------------------------------------------

**Softwares:**

**bwa:** /softw/bwa/bwa

**samools: ** /softw/samtools/samtools

**picard:** /softw/picard.jar

**GATK:** /softw/gatk/gatk

--------------------------------------------------------------------
**Step 1: Index the Reference Genome:**

* _Generate the index files for mapping using bwa:_

`/softw/bwa/bwa index -a bwtsw hs37d5_chr22.fa `

* _Generate index files for picard and GATK:_

`/softw/samtools/samtools faidx hs37d5_chr22.fa `

* _Generate the dictionary for GATK:_

`java -jar /softw/picard.jar CreateSequenceDictionary REFERENCE=hs37d5_chr22.fa OUTPUT=hs37d5_chr22.dict` 


`ls`

hs37d5_chr22.fa

hs37d5_chr22.dict

hs37d5_chr22.fa.amb

hs37d5_chr22.fa.bwt
hs37d5_chr22.fa.pac

hs37d5_chr22.fa.ann

hs37d5_chr22.fa.fai

hs37d5_chr22.fa.sa

mysample_1.fastq
mysample_2.fastq

--------------------------------------------------------------------

**Step 2: Map your sequencing reads to the reference genome:**

`/softw/bwa/bwa aln -q 15 -f mysample_1.sai  hs37d5_chr22.fa mysample_1.fastq `

`/softw/bwa/bwa aln -q 15 -f mysample_2.sai  hs37d5_chr22.fa mysample_2.fastq `

`/softw/bwa/bwa sampe -f mysample.sam hs37d5_chr22.fa mysample_1.sai mysample_2.sai mysample_1.fastq mysample_2.fastq `


**Output of this step is -> mysample.sam**

**Let's try to view the sam file:**

`less mysample.sam`

`/softw/samtools/samtools view -h mysample.sam`

--------------------------------------------------------------------

