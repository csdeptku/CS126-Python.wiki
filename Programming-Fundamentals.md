## Computer Components

A computer is a device that has multiple _hardware_ components. Each component performs a distinct task. The computer's brain is its Central Processing Unit (CPU) and memory. The CPU performs basic arithmetic and logical operation using the Arithmetic and Logic Unit (ALU). The memory is of two kinds. One is the short-term memory that is cleared out when your program is terminated. Usually, one way to implement short-term memory is using Random Access Memory (RAM). Another type is secondary storage. Modern computers use solid-state drives (SSD), which are very fast but a lot slower than RAM. Larger data is stored on the secondary storage. When needed, parts of the data can be loaded into the RAM. Programming languages often have ways to use both the RAM and secondary storage. 


<img src='https://github.com/csdeptku/CS126-Python/blob/main/images/cpu.jpg' width="300" height="240" >

<img src='https://github.com/csdeptku/CS126-Python/blob/main/images/dram.jpg' width="300" height="166" >

## The Role of Languages and Translators 

We use programming languages to communicate with computers. We construct sentences that translate to commands for a computer's CPU to execute. These sentences are not immediately understandable by the computer. To bridge this gap, we use a program called the **compiler** or the **translator** to translate our program (that is written in Python) to **machine code**. As programmers, we write programs, which will be translated by the compiler to machine code. When we would like to execute the program, the **operating system** assists us in loading our program into short-term memory (RAM). When the program is in RAM, the CPU starts executing the instructions in our program until the last instruction is executed. 

![](https://github.com/csdeptku/CS126-Python/blob/main/images/python-logo.png)

## Sequential Execution 

Programs consist of lines of code. Each line is an **instruction** for the CPU to execute to achieve a specific goal. For example, an instruction can simply be to compute `x/y`. As a programmer, we specify that we would like to know the result of dividing `x` by `y`. The CPU starts executing these instructions starting with the first line of code in our program. Once the first line of code is executed (without any problems), the CPU goes to the next line of code. This **sequential** execution continues until the last line of code is executed. As we may imagine, the CPU will not correct our mistakes or do things that we did not specify in a computer program. Instead, the CPU will do what we ask, even though what we ask may not be correct. Therefore, it is the job of the program to make sure that the program performs what it should do. 

## Data to Information

A major benefit of computer programs is to transform **data** into **information**. Data can be in many forms. For example, you could collect the grades of all students at the 10th grade's mathematics course across all public high schools. We may write a simple program to produce the average of all the grades and their standard deviations. Further, we may print the maximum, the median, and the minimum grade for all students. These (and more complicated applications) are the information that will be produced from the programs we write. Special to the Python language, we have many simple and efficient tools in the language that can aid us to collect and store data in memory, perform the computation that we need, and then print the final information that will be used in our daily work. 

## Syntax and grammar

Similar to natural (human) languages, computer programming languages have specific grammar. Those who develop these languages specify how a program's statement must be written correctly. The major duty of the compiler is to check the program against the language grammar to conclude if the program has correct **syntax** (written correctly). If our program is not written correctly, the compiler will produce a **syntax error** and will not translate our program into machine code. Therefore, we will not be able to execute our program. 
