A library is a place we go to borrow books written by others and use them for many different purposes. The author of a book shares his ideas, findings, and work with others so we can benefit from the collection of works done by others and produce our own works. Similar to the idea of a physical library 📚, programming languages often have **libraries** that have a lot of programs we can borrow and use in our programs. This is to prevent writing the same programs over and over again. Python also has many libraries. We will explore some of those libraries that are basic and easy to use, especially for scientists. 

## The Math library

We can tell Python that we want to borrow programs from a specific library using the ``import`` keyword. After importing a library, we can use some of the functions or constants defined in the library. For example, we can borrow the ``pi`` number from the math library: 

```python
import math
print(math.pi)
```

The Math library has many other useful functions and constants: 

```python
x = 1.6
y = math.floor(x)
y = math.ceil(x)

x = 6
y = math.factorial(x)
y = math.exp(x)
y = math.log(x,10)
y = math.sqrt(x)

r = math.radians(90) #convert x from degrees to radians
d = math.degrees(r) #convert x from radians to degrees

math.cos(r) #x is in radians
math.sin(r)


print(math.pi)
print(math.e)
print(math.tau)
print(math.inf)
print(math.nan) 
```
