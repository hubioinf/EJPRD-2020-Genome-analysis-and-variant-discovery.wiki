## **Introduction to Linux**

In this session, we will learn the Linux command line.

1) Open the terminal application on your computer. For this, you should have completed the Prerequisites task.
 https://github.com/hubioinf/EJPRD-2020-Genome-analysis-and-variant-discovery/wiki

2) You already received your user number and relevant password in your email. (user1, user2 etc.)

example: ssh userX@46.221.3.123 -p 2222 

password: your given password

3) Ok now, we are inside the course's server. Let's see what's inside. 

`ls`

This Lists directory contents in your home folder
we have a file "samplefile"

4) Now let's go up/back one folder
`cd ..`

and then one more 

`cd ..`

and now let's go back to your own folder

`cd home/userX`

This Changes the current directory.

5) You need to see the current working directory 

`pwd`

This Displays the present working directory.

6) to inspect an inside of a file

`head samplefile`

lists the first 10 lines of a particular file

`tail samplefile`

lists the last 10 lines of a particular file

7)other options to inspect an inside of a file 

`more samplefile`

OR

`less -S sample file`

*this is more like an excel look, right?

8) copy or move files from one location to another/duplicate files

`a) cp samplefile samplefile2`

`b) ls`

now we have 2 samplefiles with different names

*you can also copy the file to a different location

*Please do not use move (mv) unless you need to. 

This might cause corruption when moving to a new location w/o back-up!

`c) Let's remove the duplicate file (samplefile2)`

`a) rm samplefile2`

*Please be careful while using remove because there's no turning back from this. DO NOT USE rm and * together ever. For removing folders you need to use rm -rf

`b) ls`

now we're back to displaying only one file (samplefile)

8) To select one column from file (also see awk for more options)

`a)cut -f2 samplefile > a`
`b)head a`

9) Let's Concatenates files. This is mostly useful when different chromosomes files come in different files and you need to cat them one by one.

`wc samplefile`
first, count the lines in the current file

`cat samplefile samplefile > samplefile_new`
now we concatenate the sample file twice

`wc samplefile_new`

We have doubled the lines, Great!

10) Find a pattern with grep

`grep 5747 samplefile`

This greps the line(s) that has this pattern. Very useful when you have millions of lines in a file!

11) Displays the online manual. 

`man cat`

12) Clears the screen.

`clear` 

13) Let's see what we typed in this session 

`history`

14) Exits the shell or your current session

`exit/logout`

