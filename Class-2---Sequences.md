SUMMARY
Sequences:
Lists
Tuples
Sets
Dictionaries
Shallow Copy vs Deep Copy

A sequence is a type of variable that holds multiple values at once

Each value can be individually accessed by means of indexes or keys

Python implements four types of sequences: lists, tuples, sets, and dictionaries

LISTS

A list is an integer-indexed collection

Lists are created using square brackets, and commas to separate different elements

Elements can be accessed using [index]
```c
#!/usr/bin/python3

colors = ["blue","yellow","white","green"]

print(colors)
print(colors[0])
```
Lists have methods to append, insert, remove, sort, search, count, etc.

```c
#!/usr/bin/python3

my_list = [1, 2, 4, 3, 2, 9]
my_list[1] = 5
my_list.append(8)
print("after appending:",my_list)
my_list.remove(4)
print("after removing:",my_list)
my_list.sort()
print("after sorting:",my_list)
print("number of twos:",my_list.count(2))
print("index of 3:",my_list.index(3))
```

There are functions to get the length, len(), maximum, max(), and minimum, min() of lists

```c
#!/usr/bin/python3

my_list = [1, 2, 4, 3, 2, 9]

length = len(my_list)
max_val = max(my_list)
min_val = min(my_list)
print(my_list)
print("length:", length, ", max:", max_val, ", min:", min_val)
```

TUPLES

Like lists, tuples are integer-indexed collections

However, once created, a tuple cannot be changed

Created using round brackets

```c
#!/usr/bin/python3

BEATLES = ("John Lennon","Paul McCartney","George Harrison","Ringo Starr")

print(BEATLES)
print(BEATLES[0]) #fine
print(len(BEATLES)) #fine
#BEATLES[0] = "nicki_minaj" #error
#BEATLES.append("Justin Bieber") #error
```

SETS

Sets are non-indexed collections

Created using curly braces

You can edit sets using add() or remove()

```c
#!/usr/bin/python3

guitar_players = {"Jimi Hendrix", "Jimmy Page", "Eric Clapton"}
print(guitar_players)
guitar_players.add("Ahmed Khan")
print(guitar_players)
guitar_players.remove("Jimi Hendrix")
print(guitar_players)
```

Python has a number of set operations:

→ A | B all elements in either A and B

→ A & B all elements in both A and B

→ A - B all elements in A not present in B

```c
#!/usr/bin/python3

best_players = {"Messi", "CR7", "Kaka", "Cannavaro","Ronaldinho", "Shevchenko", "Nedved", "Ronaldo"}
brazilian_players = {"Neymar","Kaka","Romario","Ronaldo","Ronaldinho",}

print(best_players | brazilian_players) #all players in both sets
print(best_players & brazilian_players) #brazilian best players
print(best_players - brazilian_players) #non-brazilian best players
print(brazilian_players - best_players) #brazilian who are not in the best players set
```

DICTIONARIES

Dictionaries are collections of key/value pairs

Created using curly braces and key/values pairs separated by colons

You can retrieve an element value using its key

```c
#!/usr/bin/python3

codes = {"Toronto":416, "Montreal":514, "Vancouver":604}
print(codes)
print(codes["Toronto"])
print(codes["Vancouver"])
```

New items can be added using:
```c
dic_name[new_key] = new_value
```

Existing items can be deleted using the del keyword like in del dic_name[key]

```c
#!/usr/bin/python3

codes = {"Toronto":416, "Montreal":514, "Vancouver":604}
print(codes)

print(codes["Vancouver"])
codes["Calgary"] = 540
del codes["Vancouver"]
print(codes)
```

CONVERSIONS

You can convert one type of collection into another using: list(), tuple(), set(), and dict()

Some conversions might not be possible

Some conversions might incur a loss of information

```c
#!/usr/bin/python3

colours_list = ["blue", "green", "red"]
colours_tuple = tuple(colours_list)
colours_set = set(colours_list)
#colours_dict = dict(colours_list) #error
```

OVERVIEW
Type	           Index	Duplicates	Mutable
list	           integer	stores	        yes
tuple	           integer	stores	        no
set	           n/a	        drops	        yes
dictionary	   key	        n/a	        yes


SHALLOW COPY VS DEEP COPY
Assigning a list, set, or dictionary, to a new variable creates a shallow copy

Changing the new variable affects the original variable

```c
#!/usr/bin/python3

even_numbers = [0,2,4,6]
numbers = even_numbers
numbers.append(8)
print(numbers)
print(even_numbers) #changed!
```

A deep copy can be made using the copy package

Changing the new variable does not affect the original variable. Default method for immutable variables

```c
#!/usr/bin/python3
import copy

even_numbers = [0,2,4,6]
new_numbers = copy.deepcopy(even_numbers)
new_numbers.append(8)
print(new_numbers)
print(even_numbers) #no changes
```




