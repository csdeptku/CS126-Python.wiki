Sometimes we wish to repeat something with a specific schedule and until a specific deadline. Repetition happens in our daily life. We wake up in the morning, attend our classes until we graduate from college. This is a schedule that repeats daily and finishes when the student graduates. There are many more things that we repeat at various speeds and deadlines. To solve problems with computers, we need ways to tell the CPU to repeat some of our instructors with a specific schedule. 

Repetition needs three components:  
1. start of the repetition, 
2. steps towards completing the repetition, and
3. the end of the repetition. 

For example, a computer program may be required to receive a list of numeric values from the user and print the average of those values on the screen. We have learned before that we can do [this](https://github.com/csdeptku/CS126-Python/wiki/05-Lists) simply by calling the built-in ``sum`` and ``len`` functions. However, one might wonder how those functions work? How does ``sum`` compute the sum of the values in a list ``L`` and how does ``len`` count the number of elements in ``L``? 

These and many other functions work using _repetition_ statements, specifying the start of the repetition (start of the list), the progress towards the end of the repetition (examining each element in the list), ending with an end _condition_ (end of the list). 
If we wanted to describe how ``sum`` works without using a digital computer, we'd follow the following procedure. Given a list of numbers ``L``, a variable ``s=0``, and a counter variable ``i=0``, 

1. start with the ith element ``e`` of ``L`` and add it to ``s``. 
2. Next, advance ``i`` with one. 
3. Check if ``i < len(L)``, repeat Step 1. Otherwise, stop. 

For example, given the following as the list ``L``, we will start with ``i=0`` (the first index in the list) and ``s=0``, a variable to keep track of the sum of the elements. Starting with the first element, we will add 5 to ``s`` and add one to ``i``. Then, we check if ``i < len(L)``, which means checking if ``1 < 10``. The condition is true. Step 3 says that we now should go back to Step 1. We will now add 9 to ``s``, which makes the value of ``s`` 14, and add one to ``i``, making it 2. This continues until ``i`` becomes 10, in which case the condition ``i < len(L)`` becomes false. 

<table>
<tr>
<td>5</td>
<td>9</td> 
<td>0</td>
<td>12</td>
<td>3</td>
<td>4</td>
<td>8</td>
<td>8</td>
<td>6</td>
<td>7</td>
</tr>
</table>

To write the steps above in Python, we need a way to write a _repetition_ statement. One such statement is called a _while_ loop: 

```python
while condition: 
   body 
```

A while-loop starts with a condition (an expression with a Boolean value). If the condition is true, similar to an if-statement, the _body_ of the while loop is executed. The difference with an if-statement is that when the body of the if-statement is executed, the computer moves on to the statement after the if-statement. With the while loop, when the computer finishes the execution of the body, it checks the condition again. If the condition is _still_ true, the body of the while loop is executed again. This is repeated until the condition of the while loop becomes false. 

One way to use a while loop is using an _iterator_ variable. We set an initial value for the iterator variable, define the condition of the while loop for a limit on the value of the iterator, and _increment_ the value of the iterator inside the body of the while loop. This way, we can start, increment, and end using the iterator variable. 
Going back to the procedure above, we can write the program using an iterator-based while loop.  

```python
L = list(map(eval,input().split())) 
s = 0 
i = 0 
N = len(L)
while i < N: 
   s+= L[i]
   i+=1
```

This program receives a list of numeric values from the user. Then, the variable ``s``, called the accumulator, keeps track of the sum of the values in the list that we have checked so far. The iterator ``i`` helps us to go through each element in ``L`` as it starts with index 0 and ends with index ``len(L)-1``. The end is specified in the condition of the while loop (``i < N``). Inside the while loop, we add the current element in ``L`` to our accumulator ``s``. To progress towards the end of the list, we advance the iterator by adding one to it. 
