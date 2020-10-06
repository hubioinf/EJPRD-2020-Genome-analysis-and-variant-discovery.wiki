## **Introduction to Next Generation Sequencing and Data types**

In this session we will learn the basic concepts of Next Generation Sequencing (NGS), data types and quality control. Although this session mostly consists of theoretical content, we will perform a hands-on-practice at the end.

1. Go to the data folder: 

cd /home/data

2. You should see three different fastq data. We will perform a quality control on the compressed single-end NGS data: 'single_end_data.fastq.gz' Let's unzip it!

gunzip single_end_data.fastq.gz

3. Let's check if we're doing well

ls

4. Now we see that .gz extent is gone. Now, name of the NGS data should be like 'single_end_data.fastq'. Let's see how fastq files look like.

head -50 single_end_data.fastq 

5. As you learned before, we are now using head command to view the first 50 lines of our sample fastq data. Let's try something different. 

tail -50 single_end_data.fastq | head -10

6. Now we used head command to view lines from 50 to 60 from the data 'single_end_data.fastq' and that should be 10 lines. We use '|' (pipe) when the output of each process directly works as input for the next one.  




 