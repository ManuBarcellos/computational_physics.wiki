
# Goal of the lab:
The goal of this lab was to help to review some of the basics of python.

# Overview:
We review some basics of python, such as: 
### Python syntax
We fixed some codes that were wrong, so that we could be more familiar with the syntax
### Markdown 
We reviewed how to write in bold and italics, and also some LaTex symbols
### Formatted printing 
We reviewed formatted print statements to print out variables according to the number of decimal places that we want. <br>
Ex: print pi to 5 decimal places
```python
print(f"pi is approximately equal to: {pi:.5f}")
```
### Lists 
We tested our understanding of Python lists. <br>
Ex: Make an empty list and use the append function to add to it the following numbers (16, 25, 121, 169, 225)
```python
list = []
list.append(16)
list.append(25)
list.append(121)
list.append(169)
list.append(225)

print(list)
```
### Loops 
We tested our understanding of loops in python, such as while loops and for loops. <br>
Ex: Use a while loop to add up the multiples of 3 (starting at 0), while the total is less than 100.
``` python
sum = 0
x = 0
while sum + x <= 100:
  if x%3 == 0:
    sum = sum + x
  x += 1
print(sum)
```
### Conditionals 
We tested our understanding of conditional statements (if statements). <br>
Ex: Test whether or not 18/2 is the same as 36/4
``` python
if 18/2 == 36/4:
  print('they are the same')
else:
  print('they are not the same')
```
### Functions 
We reviewed how to work with functions in python. <br>
Ex: Write a function called feet2miles that takes in 1 argument, feet and returns the equivalent number of miles. Set the default value of feet to be 100. For reference, there are 5280 feet in a mile.
``` python
def feet2miles(feet = 100):
  """  this function transforms the distance from feet to miles """
  miles = feet/5280
  return miles

# This part is for testing the above.

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)
```
### Basic plotting
We reviewed how to plot some graphs and also subplots. <br>
Ex: Heigth vs. time <br>
```python
def h(t):
  return 50 + 15*t - (9.8*t**2)/2

time = np.linspace(0, 5.07, 100)
height = h(time)

plt.figure()
plt.plot(time, height)
plt.title("Height vs Time")
plt.xlabel("Time (s)")
plt.ylabel("Height (m)")
```
<img width="573" alt="Captura de Tela 2025-01-31 às 9 05 20 PM" src="https://github.com/user-attachments/assets/77a81e0f-8921-43f9-9497-9e8178c602cb" />

