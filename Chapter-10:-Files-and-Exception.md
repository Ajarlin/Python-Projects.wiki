# Files and Exception

### Reading from a file

**open()**   
Open justs needs one argument, the name of the file you want to open.
```python
with open('numbers.txt') as file_object:
```

**read()**  
Once we open the file we need to read it,
```python
with open('numbers.txt') as file_object:
    contents = file_object.read()
```

**close()**  
You can close the file using close()
```python
with open('numbers.txt') as file_object:
    contents = file_object.read()
print(contents)
```



### File Paths
open() without a file path can only open a file if its stored in the current directory.
```python
with open('/user/jarlin/files/numbers.txt') as file_object:
    contents = file_object.read()
print(contents)
```

### Reading Line by Line
```python
with open('/user/jarlin/files/numbers.txt') as file_object:
    for line in file_object:
        print(line)
print(contents)
```

### Making a List of Lines from a File
```python
with open('numbers.txt') as file_object:
    lines = file_object.readlines()

for line in lines:
    print(line.strip())
```

# Writing to a File
'w' write mode  

```python
filename = 'program.txt'
with open(filename, 'w') as file_object:
    file_object.write("I love programming")
```

# Exceptions
Python uses special objects called exceptions to manage errors that arise during a program's execution.  
If you don't handle the error, the program will halt and show a traceback.  

Exceptions are handled by try-except blocks, which will make the program continue to run even with errors

```python
try:
    print(5/0)
except ZeroDivisionError:
    print("You can't divide by zero!")

```