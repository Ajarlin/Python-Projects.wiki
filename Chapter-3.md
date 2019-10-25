# Introducing Lists
A list is a collection of items in a particular order  
They can include a list that includes letters of the alphabet, digits from 0-9, names, dates, and so on.  

## Example of a list
```python
#bicycle brands
bicycles = ['trek', 'cannondale', 'redline', 'specialized']
print(bicycles)
```

## Accessing an Element in a List
```python
bicycles = ['trek', 'cannondale', 'redline', 'specialized']
print(bicycles[0])
# Will print trek, the first value of the list
```

### Index Positions start at 0, Not 1
list[**-1**] would return the value in the last index of a list  
In this case **bicycles[-1]** would return **specialized**

###
```python
#EX: Using Index in a list 
bicycles = ['trek', 'cannondale', 'redline', 'specialized']
msg = f"My first bike was a {bicycles[0].title()}"
```