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

