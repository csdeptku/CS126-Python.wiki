Processing data is the main reason behind the design of modern digital computers and programming languages. We are often faced with large datasets for which we have methods to produce the necessary information. However, executing those methods without digital computers is nearly impossible. Imagine if you're given the task of computing the average grade in the final mathematics exam for the students of the 12th grade in an entire country. You will take a long time, get tired soon, and make a lot of mistakes. Instead, we can write a few lines of code to load the data for all students from the long-term memory (also called secondary storage) to the short-term memory (such as RAM), followed by a few more instructions for the computer to compute the average of the grades for all students in a much smaller fraction of time compared to a human as a computer. 
Here, we will learn about a basic file structure called the Comma Separated Format (CSV) used to store data on secondary storage. We will write a program to load data from a CSV file into memory (represented by a list variable) and then compute an average. 

The CSV file format is simple. Each line has values that are separated by commas. Each value represents a column and each line represents a column. Thus, we can have a simple matrix structure in a CSV file. Python has a nice way of reading a CSV file by using the CSV library. Whenever we need to load data from a file into memory, we need to tell the computer to _open_ the file for reading. Then, we will tell the CSV library to prepare for reading from the opened file by creating a reader object. Once we do that, we can loop through the reader object to reach each row from the CSV file and store it into a list we call ``data``. Each row itself is stored as a list. Thus, we can think of the ``data`` list as a list of lists. That is, each element of the list ``data`` is itself a list that captures a row from the file we loaded into the memory. 

Suppose that the file we want to read is called ``students.csv`` and is stored in the folder in which we will store our program. 

```python
import csv
f=open('students.csv','r')
reader = csv.reader(f)
data=[]
for row in reader:
   data.append(row)
```

This program opens the file, prepares a _reader_ object to read the CSV file, defines the data variable, and loops through the file to store all the rows in ``data``. 
Assume that each row has values for two columns, one is the student name and another is the student exam grade. Our job is now to compute the average of all grades and display it on the screen. 

```python
import csv
f=open('students.csv','r')
reader = csv.reader(f)
s = 0 
n = 0 
for row in reader:
   n+=1 
   s+= row[1] 
print(s/n) 
```

We change the program a little bit to compute the average directly. Instead of storing all the data in a variable, we only read each row, add the current grade to a sum variable and count the number of records we're reading. Finally, we compute and print the result of ``s/n``, which exactly gives us the average of all grades. 