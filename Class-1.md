SUMMARY

Python Scripts
Importing packages
Gathering user's input
Logical Statements (if-else)
Indentation and Nested Logical Statements
PYTHON SCRIPTS

PYTHON SCRIPTS

A Python Script is plain text file containing instructions

Similar to Bash scripts, but better looking

Shebang lines are necessary

```c
#!/usr/bin/python3

print("Hello World")
```

Like Bash scripts, they can be called by entering their name in the terminal

Also like Bash scripts, they require permission to be executed

```c
>>chmod +x first_script.py
>>./first_script.py
```

Scripts can be written in any text processor or IDE

I suggest Visual Studio Code

It helps with keeping multiple scripts organized and with indentation

It comes with an integrated terminal

GATHERING USER'S INPUT

input can be used to get the user's input

It always returns a string with the user's input

Common conversions: eval, int, and float

```c
#!/usr/bin/python3
last_name = input("What is your last name?")
first_name = input("What is your first name?")
age = input("What is your age?")

print("Hi", first_name, last_name)
print("You are", age, "years old.")
print("In 10 years you will be", eval(age) + 10, "years old.")
```

IMPORTING PACKAGES

Python uses packages to perform specific tasks

There are packages for nearly everything.

Packages are loaded using the import command

```c
#!/usr/bin/python3
import math #importing the math package

PI = math.pi

print(math.factorial(4))
print(math.log10(1000))
print(math.sin(PI/2))
```

Packages should be loaded at the start of the script

Loading a package executes a script under the hood.

Its constants, functions, and classes are placed under the package name's namespace

```c
#!/usr/bin/python3
import math #importing the math package

PI = math.pi

print(math.factorial(4))
print(math.log10(1000))
print(math.sin(PI/2))
```
GATHERING USER'S INPUT
The sys package allows you to collect arguments passed during script call

A list argv will contain the script's name and all arguments

argv[0]: script's name, argv[1]: first argument, argv[2]: second argument...

```c
#!/usr/bin/python3

import sys
last_name = sys.argv[1]
first_name = sys.argv[2]
age = sys.argv[3]

print("Hi", first_name, last_name)
print("You are", age, "years old.")
print("In 10 years you will be", eval(age) + 10, "years old.")
```
Command to Run with args:
```c
./arg_input.py jar ahmed 25
```

LOGICAL STATEMENTS
```c
if logical statement:
   #does something...
elif another logical statement:
   #does something else...
else:
   #does something else...
```

Logical statements always use boolean algebra

Only two possibilities: true or false

Can use comparison and logical operators:

→ var <= CONST

→ var1 == var2

→ var1 <= CONST1 and var2 >= CONST2

```c
#!/usr/bin/python3
age = input("What's your age?")

if eval(age) >= 19:
    print("Welcome to our game!")
else :
    print("Unfortunately you're too young to play")
```

```c
#!/usr/bin/python3
age = input("What's your age?")

if eval(age) >= 19:
    print("Welcome to our game!")
elif eval(age) >= 16:
    print("welcome to our PG version")
else:
    print("Unfortunately you're too young to play")
```

INDENTATION
Indentation matters in python

It indicates which lines of code go together
```c
#!/usr/bin/python3
age = input("What's your age?")
if eval(age) >= 19:
    print("Welcome to our game!")
    print("I hope you enjoy!")
elif eval(age) >= 16:
    print("welcome to our PG version")
    print("I hope you enjoy!")
else:
    print("Unfortunately you're too young to play")
```
Always use 4 spaces

NESTED LOGICAL STATEMENTS
Indentation can be used to create nested statements
```c
#!/usr/bin/python3

answer = input("Do you want to pass?")
if answer == "yes":
    answer = input("Are you willing to work hard?")
    if answer == "yes":
        print("Well done, you are probably going to do great!")
    else:
        print("I have some bad news for you...")
else:
    print("There is always next year...") 
```





