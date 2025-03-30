## Goal:
Numerical integration techniques allow us to approximate the area under a curve when an analytical solution is difficult or impossible to obtain. In this lab, we implement the trapezoid method, compare it with Python's built-in integrators, and explore Monte Carlo integration.

## Overview:
### Part 1: Trapezoid Integration Method
We defined a function to compute the integral of a function using the trapezoid rule.
```python
# write your function here
def trap(y, x):
  '''
  Integrates using the trapezoid method.

  Parameters:
  y array
  x array

  Return:
  The integral of the function
  '''
  sum = 0
  for i in range(0, len(x)-1):
    sum += ((y[i]+y[i+1])/2)*(x[i+1]-x[i])

  return sum
```

### Part 2: Area Under a Half Circle
- Using the equation of a circle: $y = \sqrt{r^2 - x^2}$
```python
# write your function mycircle here
def mycircle(x, r=2):
  '''
  Calculates the y coordinate

  Parameters:
  x
  r=2

  Return:
  y value of the circle
  '''
  y = np.sqrt(r**2 - x**2)

  return y
```

- Computing the integral:
```python
x = np.linspace(-2,2,100)
y = mycircle(x, r=2)
area = trap(y, x)
print(f'{area:.5f}')
```
The calculated area was 6.27644

- Error analysis:
```python
real_area = 2*np.pi*2**2/4
print(f'{real_area:.5f}')

#Percent error
pe = ((area-real_area)/real_area)*100
print(f'The Percent error is: {pe:.5f}')
```
The actual value is: 6.2832

The Percent error is: -0.10742

- Comparing the calculated value with the actual value:
```python
# Comparing
print('Is the calcuated value close to the actual value(6.2832)?')
print(math.isclose(2*np.pi*2**2/4 , 6.2764, abs_tol=0.10742))
```
Is the calcuated value close to the actual value?
True

- Increasing Accuracy
Increasing the number of x-values to 1000 improves accuracy:
```python
x = np.linspace(-2,2,1000)
y = mycircle(x, r=2)
area1 = trap(y, x)
print(f'{area:.5f}')
pe = ((area1-real_area)/real_area)*100
print(f'The Percent error is: {pe:.5f}')
```
The calculated area was: 6.28297