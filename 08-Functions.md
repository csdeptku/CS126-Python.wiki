## Overview 

Functions are subprograms that package a sequence of program statements for execution when needed. A function must be defined before it can be used. Some of the functions are [built-in](https://docs.python.org/3/library/functions.html) functions that are already defined in Python and we can just use them. Others come from the standard [libraries](https://docs.python.org/3/library/) or libraries that can be installed using package managers such as [pip](https://docs.python.org/3/installing/index.html). Here, we will see how we can define a _programmer-defined_ function and what it means to _return_ values from functions and _call_ functions.

## Defining functions

To define a function, we will need a way to tell the compiler that here is a definition of a function. This is done by using the keyword ``def``, which means define.

```python
def square(x):
   return x**2
```

The square function above is a programmer-defined function that is named ``square`` (according to Python naming rules) takes a single _parameter_ ``x`` and _returns_ x<sup>2</sup>. This is only the definition of the function. When we run the program above, nothing happens because we did not tell the CPU when and how to execute the function ``square``. To do that, we should call ``square`` and supply it with a numeric value to get the square of that numeric value.

```python
def square(x):
   return x**2

value = eval(input('Enter a number: '))
print('Squared:', square(value))
```

In this program, we take a ``value`` from the user and print value<sup>2</sup> by _calling_ ``square``. When executing the program above, the CPU starts the execution by asking the user for ``value`` and converting it to a numeric type using ``eval``. Then, when executing ``print``, to get the value that must be printed, the CPU jumps to the execution of ``square`` as specified by our program. Only at this time, the CPU fully executes ``square``, evaluates the expression ahead of the ``return`` statement, and _returns_ the result back to where the function was called. The returned result is then given to ``print`` to be displayed on the screen. 

## Functions with no return 

There could be functions that do not return anything. One such function is the ``print`` function, which only takes its input arguments and displays them on the screen. For example, a statement such as ``x = print(1)`` has no special effect beyond printing ``1`` on the screen. The variable ``x`` will not contain any value after executing the statement. These functions have no return statement. 

```python
def f():
   print('Hello and welcome to my program. Below are the instructions on how to proceed.')
```

``f`` is only used to print a message when needed. This is useful to only call ``f`` to produce the message instead of repeating the message throughout the program. When we need to change the message, we only have to change the _body_ of the function ``f`` to include the updated message. 
