## **Introduction to Next Generation Sequencing and Data types**

In this session we will learn the basic concepts of Next Generation Sequencing (NGS), data types and quality control. Although this session mostly consists of theoretical content, we will perform a hands-on-practice at the end.

1. Log in to the server with the username and given password (user1, user2 etc.).

ssh userX@46.221.3.123 -p 2222

password: your given password

2. Go to the data folder: 

cd /home/data

3. You should see three different fastq data. We will perform quality control on the compressed single-end NGS data: 'single_end_data.fastq.gz'. Copy this file in your home directory. 

cp /home/data/single_end_data.fastq.gz /home/userX/

4. Go to your home folder. 

cd /home/userX/

5. You should see the sample NGS data: 'single_end_data.fastq.gz'. Let's unzip it!

gunzip single_end_data.fastq.gz

6. And check if we're doing well

ls

7. Now we see that .gz extent is gone. The name of the NGS data should be like 'single_end_data.fastq'. Let's see how fastq files look like.

head -n50 single_end_data.fastq 

8. We used the 'head' command to view the first 50 lines of 'single_end_data.fastq' and now ready to perform quality control.

/softw/FastQC/fastqc /home/userX/single_end_data.fastq

9. The results of quality control is in 'single_end_data_fastqc.html'. You will not download this file on your computer on this course. 

https://github.com/hubioinf/EJPRD-2020-Genome-analysis-and-variant-discovery/blob/master/single_end_data_fastqc.pdf

and open it in a web browser like Google Chrome. You will see a document that is made up of different sections. Do not try to download this file into your computer. Visit 'https://www.bioinformatics.babraham.ac.uk/projects/fastqc/good_sequence_short_fastqc.html' for an example.

10. Let's assume

/softw/fastx_toolkit-0.0.14/src/fastx_trimmer/fastx_trimmer -l 220 -f 4 -i /home/userX/single_end_data.fastq -o /home/can/single_end_data_trimmed.fastq

11. In the command above, [-f ] refers to the first base to keep, and [-l ] refers to the last base to keep. Also [-i ] and indicated the input and [-o ] specifies the output file. We are trimming the first 4 and the last 220 nucleotides for this example since these are low quality reads. In this step, we will use a different tool that is designed to provide fast all-in-one preprocessing for fastq files. This tool is called 'fastp' and counts total reads and bases as well as Q20 and Q30 bases. 'fastp' tool also eliminates low quality and short reads with adapters. It also removes PCR duplicates for better data quality. Let's try this one-line command!

/softw/fastp -i /home/userX/single_end_data_trimmed.fastq -o /home/userX/single_end_data_trimmed_fastp.fastq

12. Now, for the final step, we should check the quality of trimmed and processed fastq data. 

/softw/FastQC/fastqc /home/userX/single_end_data_trimmed_fastp.fastq 

13. Just download the FastQC report for the final data 'single_end_data_trimmed_fastp_fastqc.html'. Let's see what we typed in this session.

history

14. Now we can close the current session and log out from the server.

logout