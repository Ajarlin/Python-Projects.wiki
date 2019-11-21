# User Input and While Loops
### Input()  
The function pauses your program and waits for the user to enter some text. Once it retrieves the input, it assigns it to a variable.   
Python interprets Input values as a string

```python
height = input("How tall are you, in inches: ")
height = int(height)

if height > 48:
    print("You are tall enough")
else:
    print("\n You'll be able to ride when you're a little older.")
```

### While Loop
A loop that runs as long as the condition is true.  

```python
curr_num = 1
while curr_num <= 5:
    print(curr_num)
    curr_num+=1
```

### Let the user quit  
```python
prompt = "Tell me something, and I will repeat it back to you."
prompt += "\n Enter 'quit' to end the program."
msg = ""
while msg != 'quit':
    msg=input(prompt)
    print(msg)
```

### Using A Flag

```python
active = True
while active:
   msg = input(prompt)
   
   if msg == 'quit':
        active = False
   else:
        print(msg)
```

### Using break to Exit a flag
```python

while True:
   msg = input(prompt)
   
   if msg == 'quit':
        break
   else:
        print(msg)
```