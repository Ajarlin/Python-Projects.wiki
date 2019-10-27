# IF Statements
We use If statements to examine a set of conditions and deciding which action to take based on actions.

### if and else Example
```python
cars = ['audi', 'bmw', 'subaru', 'toyota']
for car in cars:
    if car is 'audi':
        print(car.upper())
    else:
        print(car.lower())
```

### Conditions
>car = 'bmw'  
>car == 'bmw'  
>car is 'bmw'  

Conditions like equal are sensitive to case  
**Conditions:** =, !=, >, <, >=, <=

```python
toppings = ['Pepper', 'mushroom']
for topping in toppings:
    if topping is not 'mushroom':
        print(topping)
```

### Multiple Conditions
```python
age = 19
if age < 21:
   print("You can not drink")
else: 
   print("You can drink")

if age > 18 and age < 21:
   print("You are an adult but you can not legally drink")
```

### Checking whether a value is in the list
```python
# in
req_tops = ['mushrooms', 'onions', 'onions', 'pineapple']
is_in = "mushrooms"
print(is_in in req_tops)
```

## Boolean Expressions
A **boolean expression** is just another name for a conditional test, that result being **True** or **False**

### If Statements
> if conditional_test:  
do something

### If-elif-else  
```python
age = 12
if age < 4:
    print("Admission Cost is $0")
elif age < 18:
    print("Admission Cost is $25")
else: 
    print("Admission Cost is $40")
```