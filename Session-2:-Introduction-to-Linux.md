## **Introduction to Linux**

In this session, we will learn Linux command line.

1) Open the terminal application in your computer. For this you should have completed the Prerequisites task.
 https://github.com/hubioinf/EJPRD-2020-Genome-analysis-and-variant-discovery/wiki

2) You already recevied your user number and relevant password in your email.

example: ssh userX@46.221.3.123 -p 2222 

password: your given password

3) Ok now, we are inside the course's server. Let's see what's inside. 

>ls

This Lists directory contents in your home folder

4) Now let's go back one folder
>cd ..

and then one more 

>cd ..

and now let's go back to your own folder

>cd home/userX

This Changes the current directory.

5) You need to see the current working directory 

>pwd

This Displays the present working directory.

6) to inspect an inside of a file

>head samplefile

lists the first 10 lines of a particular file

>tail samplefile

lists the last 10 lines of a particular file

7)other options to inspect an inside of a file 

>more samplefile

OR

>less -S sample file

*this is more excel look, right?

8) to select one column from file (also see awk for more options)

>cut -d "\t" samplefile




• cat - Concatenates and displays files.
• echo - Displays arguments to the screen.
• man - Displays the online manual.
• exit/logout - Exits the shell or your current session.
• clear - Clears the screen.

4)
