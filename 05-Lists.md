Data is often in the form of a sequence, which is a collection of _things_ that are in a particular order. In Python, data can be in the form of a string, which is a sequence of characters. Data can be also in the form of a **list**, which is a sequence of **data objects**. Each _element_ in a list can be of _any_ type. The syntax for creating a list is quite simple. You can create an empty list or a list with several elements in it.  

```python
L = [] 
L = [2,4,6,8] 
L = ['a','b','c','d']
L = ['C,'S',1,2,6] 
```

Notice the difference between defining a list and a string. A string is defined using quotations. A string can only contain a sequence of characters, which are also strings, individually. Lists are elements of any type. As you can see in the example above, a list can be empty, it can only contain numbers, it can only contain strings, it can contain a combination of strings and integers or it can contain any combination of data objects. 

One useful application of using strings is in the example below. Here, we have a program that takes a list of numbers from the user, calculates their statistical average, and then prints the average on the screen. In this program, we will learn several new Python tools. 

```python
S = input()
S = S.split(' ')
L = list(map(eval, S)) 
avg = round(sum(L)/len(L), 2)
print(avg)
``` 

First, we are using the ``input`` function. The user is supposed to enter the numbers one after the other separated by **spaces**. For example, the user enters ``2 4 5 6 8 10 11 19``. This value is stored as a string in ``S`` since the ``input`` function always returns a string. Next, we will use a method called ``split`` to _split_ a string into a list of elements. To tell the ``split`` method how to split the string, we will specify that each element is separated by a space. Thus, we write ``S.split(' ')``, which specifies the space as a separator argument for ``split``. The result is now a list, which will be stored in ``S``. The list looks like: ``['2', '4', '5', '6', '8', '10', '11', '19']``.

But observe something special about the list above. Its elements are all strings. That means, we cannot perform arithmetic operations on them to calculate their average. For this, we will have to convert the type for each element from string to a numeric type. Luckily, there is a built-in function that can help us achieve this. The ``map(f,v)`` function takes two arguments. One is a function name ``f`` and one is a sequence name ``v``. The ``map`` function applies the given function ``f`` to each element in the sequence ``v``. In our example, we are applying the function ``eval`` to elements of ``S``. ``eval`` is a more general form of ``int`` and ``float``. If an element in ``v`` is a string with only an integer in it, ``eval`` will convert its type to integer. If otherwise, the element has a decimal point, its type will be converted to a float. Finally, ``map`` returns a map object, which is something we do not want to deal with now. Thus, we will apply the ``list`` function to the result of ``map``. In the end, the variable ``L`` will have the value ``[2, 4, 5, 6, 8, 10, 11, 19]``.

We're almost done. We have a list of numbers ``L`` for which we want to calculate the average. All we need is a function that gives us the sum of all values in ``L``. This function is called ``sum``. Thus, ``sum(L)/len(L)`` will give us what we need. We can finally print the results. 
