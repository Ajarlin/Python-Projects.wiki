# Functions

```python
def greet_user():
    """Display a simple greeting"""
    print("Hello!")

greet_user()
```

### Passing multiple values
```python
def greet_user(*names):
    """Display a simple greeting with names"""
    print(*names)

greet_user('Jarlin', 'Billy')
```

### Passing values within a dict

```python
def greet_user(name, age, **user_info):
    """Create and display a dict"""
    user_info['user_name'] = name
    user_info['user_age'] = age

    print(user_info)

greet_user('Jarlin', 'Billy')
```