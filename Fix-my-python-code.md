### Welcome to the python101-for-kids wiki!

### 1 - what is wrong here?
```
x=123
print x 
```
Answer:

File: py-01-print.py
***
### 2 - what is wrong here?
```
for x in range(1,6):
print (x)
```
Answer:

file: py-02-loop.py
***
### 3 - what is the output?
```
x=0
while x is not 10:
    x=x+1
print (x)
print('done!')
```
Answer:

file: py-indent.py
***
### 4 - what is the output?
```
for x in range(0,6):
 print (x)
```
Answer:

file: py-03-loop.py
***
### 5 - what is the output?
```
x=2
while x is not 10:
    print(x)
    #x=x+1
    x+=1
print('done!')
```
Answer:

file: py-04-while.py
***
### 6 what will happen here?
```
x=0
while x is not 10:
    print (x)
x=x+1
```
file: forever.py
***
### 7 - what is the output?

```
for x in range(6,2,-2):
   print (x)
```
Answer:

file:py-08-reverse.py
***
### 8 - what is the output?
```
for x in range(5,0,-1):
  print (x, 'little monkeys jumping on the bed, 1 fell off and bumped his head, momma called the doctor and the doctor said, no more monkeys jumping on the bed')
```

Answer:

file: py-08-song.py
***
### 9 - what is the output?
**Lists – a set of information in a specific order that can be changed**
```
myList = ['I', "don’t", "like", "pickles", "in","my""sandwiches"]
print(myList)
```
Answer:

file: list.py
***
### 10 - what is the output?
```
myList = ['I', "don’t", "like", "pickles", "in","my","sandwiches"]
print(myList[-2])
```
Answer:

file: printlist.py
***
### 11 - what is the output?
```
pickles = ‘I don’t like pickles in my sandwiches’
pickles2= [“ I don’t like pickles in my sandwiches”]

print (len(pickles))
print (len(pickles2))
```
Answer:

file: len.py
***
### 12 - what is the output?
print(type('c')) 
Answer:

file: type.py

***
### 13 - what is the output?
```
myList = ["I", "do not", "like", "pickles", "in","my", "sandwiches."]
myList.insert(-2,"EGA")
print(myList)
```
Answer:

file list_edit.py

### 14 - explain the output?
```
myList=[1,3,5,6,9]
myList.remove(3)
print(myList)
```
Answer:

file: list_remove.py

***
### 15 - what is the output?
```
a=5 #0000 0101
b=3 #0000 0011
c=a&b
d=a|b
print(c)
print(d)
```

Answer:

file: bit.py

***
### 16 - what is the output and why?
```
a = 20
b = 20

if ( a is b ):
   print ("Line 1 - a and b have same identity")
else:
   print ("Line 1 - a and b do not have same identity")


if ( id(a) == id(b) ):
   print ("Line 2 - a and b have same identity")
else:
   print ("Line 2 - a and b do not have same identity")

print(id(a))
print(id(b))

```
Answer:

file: identity.py

***
### 17 - Will the out be same or different?
```
# dict
d1 = {"A": 1, "B": 2}
d2 = {"A": 1, "B": 2}
print(id(d1))
print(id(d2))
```

Answer:

File: dict_mutable_identity.py

***
### 18 - what is the output?
```
2 ** 4 + 5 - 6 * 7 / 3 
```
Answer:

file:order.py

***
### 19 - make the code work for matching IP address
```
import re
pat = re.compile("^\d{2,3}\.\d{2,3}\.\d{2,3}\.\d{3,3}$")
test = pat.match("10.2.202.10")
print(test)
```

answer:

File: ip.py

***

### 20 - Sets
**A set contains an unordered collection of unique and immutable objects. **
```
x=set(['A', ' ', 'i', 'h', 'l', 'o', 'n', 'P', 'r', 'u', 't', 'a', 'y', 'T','T'])
print(x)
```

Answer:

file: sets.py

***
### 21 - Frozen sets - what is the output?
```
cities = frozenset(["Frankfurt", "Basel","Freiburg"])

cities.add("Strasbourg")
print(cities)
```
file: frozenset.py

***
### 22 - write the order of prints
```
def f():
    global s
    print(s)
    s = "That's clear."
    print(s) 


s = "Python is great!" 
f()
print(s)
```

answer:

file: function.py

***

### 23 find if identity of x and y would be same in all 3 print statement or not and why?
```
x = 3
print(id(x))
y = x
print(id(y))
y = 2
print(id(y))
```

file: memloc.py

***

### 24 - shallow copy - what will be the output?
```
colours1 = ["red", "green"]
colours2 = colours1
print("colours1:" + str(colours1))
print("colours2:" + str(colours2))
colours2[1] = "blue"

print("colours1:" + str(colours1))
print("colours2:" + str(colours2))
```

Answer:

file: shallow_copy.py

***
### 25 - what is the output?
```
a = [1,2,3,4]
b = [17,12,11,10]
r=map(lambda x,y:x+y, a,b)
print(list(r))

```
### 26 - bubble sort not working fix
```
def bubbleSort(arr):
    n = len(arr)
 
    # Traverse through all array elements
    for i in range(n):
 
        # Last i elements are already in place
        for j in range(0, n-i-1):
 
            # traverse the array from 0 to n-i-1
            # Swap if the element found is greater
            # than the next element
            if arr[j] > arr[j+1] :
                arr[j], arr[j+1] = arr[j], arr[j+1]

arr = [64, 34, 25, 12, 22, 11, 90]
bubbleSort(arr)
 
print ("Sorted array is:")
for i in range(len(arr)):
    print ("%d" %arr[i]),
```
Answer:

File: bubble.py

***

### 27 Recursion is not working fix 

```
def factorial(n):
    print("factorial has been called with n = " + str(n))
    if n == 1:
        return 1
    else:
        res = factorial(n-1)
        print("intermediate result for ", n, " * factorial(" ,n-1, "): ",res)
        return res	

print(factorial(5))
```

***
### 28 - Panda for Machine Learning
```
dict = {"country": ["Brazil", "Russia", "India", "China", "South Africa"],
       "capital": ["Brasilia", "Moscow", "New Dehli", "Beijing", "Pretoria"],
       "area": [8.516, 17.10, 3.286, 9.597, 1.221],
       "population": [200.4, 143.5, 1252, 1357, 52.98] }

import pandas as pd
brics = pd.DataFrame(dict)
print(brics)

brics.index = ["BR", "RU", "IN", "CH", "SA"]
print(brics)
```

file: panda.py
***
### 29 - Panda - Reading from csv
```
# Import pandas as pd
import pandas as pd

# Import the cars.csv data: cars
cars = pd.read_csv('./cars.csv')

# Print out cars
print(cars)

```
Ans:
file: readcsv.py