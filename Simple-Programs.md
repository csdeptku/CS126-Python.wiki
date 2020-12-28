## A Simple I/O Program

I/O refers to input and output. Programs generally receive input and produce output. Here, we will build a program that receives two numbers ``n`` and ``k`` and outputs the result of ``n ÷ k``. This program must use the ``input()`` function to receive the value of ``n`` and ``k`` from the user. If we do not use ``input()``, we will have to use a fixed value for ``n`` and one for ``k``. We can do that but it will not be a useful program. When using ``input()``, we should always remember that the type of values returned by ``input()`` is always ``string``. So, if we want to deal with numbers, we will have to convert the value we receive on ``input()`` to one of a **numeric** (``int`` or ``float``) type. Here's how we should write the program. First, receive the two values: 

```python
x = float(input())
y = float(input())
```

This program uses the ``input()`` function and immediately gives the value of the ``input()`` function to the ``float()`` function. This is to convert the type of the value (which is ``string``) to ``float``. Next, we will do the operation and print the results: 
```python
print(x/y)
```
Remember that the type of division is always ``float``. You cannot divide anything unless it is of a numeric type. 

We can improve this program to also **round** the results up to some decimal points. Luckily, there is a built-in function in Python that can be used to round real numbers to the nearest integer or to some _d_ decimal points: 

```python
z = round(x/y)
print(z)
```

Here, the round function takes only a single argument, which is a value of type float. In this case, ``round(x/y)`` will round the result of ``x/y`` to the nearest integer with three cases. 

1. If the decimal part is less than 5, then it will round down.
2. If the decimal part is more than 5, then it will round up. 
3. If the decimal is 5, then it will round to the nearest _even_ number. Example: ``round(1.5)`` and ``round(2.5)`` will evaluate to 2. 

Another way to use the round function is to round the given value up to some decimal points: 

```python
z = round(x/y, 2)
print(z) 
```

The program above will round ``x/y`` to only two decimal points. For example, if ``x/y`` was 1.456, then ``round(x/y,2)`` is 1.46. 


