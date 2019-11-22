# Classes
In object-oriented programming you write **_classes_** that represent real-world things and situations, and you create **_objects_** based on these classes.
  
Making an object from a class is called **_instantiation_**, and you work with instances of a class.

### Creating and Using a Class

Example a Dog Class  
```python
class Dog:
    """ A model of a dog """
    def __intit__(self, name, age)
```

# The __init__() method
A function that's part of a class is a _**method**_.  
A _**special method**_ that python runs automatically whenever we create a new instance based on the class.  

### The **_self_** parameter
The self parameter is required in the method definition, and it must come first before the other parameters.  Self must be include, as Python passes the self argument.  

### How to use the instance
When we call the dog instance for example, we don't need to call self.  
We call upon all the other arguments.