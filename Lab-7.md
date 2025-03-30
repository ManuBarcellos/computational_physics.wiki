## Goal:
Numerical integration techniques allow us to approximate the area under a curve when an analytical solution is difficult or impossible to obtain. In this lab, we implemented the trapezoid method, compared it with Python's built-in integrators, and explored Monte Carlo integration.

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
The calculated area is 6.27644

- Error analysis:
```python
real_area = 2*np.pi*2**2/4
print(f'{real_area:.5f}')

#Percent error
pe = ((area-real_area)/real_area)*100
print(f'The Percent error is: {pe:.5f}')
```
The actual value is 6.2832

The Percent error is -0.10742

- Comparing the calculated value with the actual value:
```python
# Comparing
print('Is the calcuated value close to the actual value(6.2832)?')
print(math.isclose(2*np.pi*2**2/4 , 6.2764, abs_tol=0.10742))
```
The calculated value (6.27644) is close to the actual value (6.2832). 


- Increasing Accuracy:

Increasing the number of x-values to 1000 improves accuracy:
```python
x = np.linspace(-2,2,1000)
y = mycircle(x, r=2)
area1 = trap(y, x)
print(f'{area:.5f}')
pe = ((area1-real_area)/real_area)*100
print(f'The Percent error is: {pe:.5f}')
```
The new calculated area is 6.28297, while the new percentage error is -0.00335. 

### Part 3: Integral of the Gaussian Distribution
- Using the equation of the Gaussian Distribution function: $f(x) = \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{1(x-\bar{x})^2}{2\sigma^2}}$

```python
def mygauss(x, mean, sigma):
  '''
  Calculates the function for the normal distribution

  Paremeters:
  x
  mean
  sigma

  Return:
  The calculated function
  '''
  f = (1/(np.sqrt(2*np.pi)*sigma))*np.exp(-(1/2)*((x-mean)/sigma)**2)
  return f
```

- Computing the Integral:

-- $-\sigma \leq x \leq \sigma$ 
```python
sigma = 1
mean = 0
x = np.linspace(-sigma, sigma, 100)
y = mygauss(x, mean, sigma)
area_gauss = trap(y, x)
print(f'{area_gauss:.5f}')
real_area_gauss = 0.682689492137
pe = ((area_gauss-real_area_gauss)/real_area_gauss)*100
print(f'{pe:.5f}')
```
Calculated value: 0.68267

Real value: 0.682689492137

Percent error: -0.00241

-- $-2\sigma \leq x \leq 2\sigma$ 
```python
sigma = 1
mean = 0
x = np.linspace(-2, 2, 100)
y = mygauss(x, mean, sigma)
area_gauss = trap(y, x)
print(f'{area_gauss:.5f}')
real_area_gauss2 = 0.954499736104
pe = ((area_gauss-real_area_gauss2)/real_area_gauss2)*100
print(f'{pe:.5f}')
```
Calculated value: 0.95447

Real value: 0.954499736104

Percent error: -0.00308

-- $-3\sigma \leq x \leq 3\sigma$ 
```python
sigma = 1
mean = 0
x = np.linspace(-3, 3, 100)
y = mygauss(x, mean, sigma)
area_gauss = trap(y, x)
print(f'{area_gauss:.5f}')
real_area_gauss3 = 0.997300203937
pe = ((area_gauss-real_area_gauss3)/real_area_gauss3)*100
print(f'{pe:.5f}')
```
Calculated value: 0.99729

Real value: 0.997300203937

Percent error: -0.00082

### Part 4: Using Python Built-In Functions
We used SciPy’s integrate.trapezoid for comparison:
```python
# import scipy.integrate.trapezoid
from scipy import integrate

# set up x and y arrays for the half circle
x = np.linspace(-2,2,100)
y = mycircle(x, r=2)

# call scipy.integrate.trapezoid to perform the integration
result = integrate.trapezoid(y, x)

# print your result and the expected answer in a formatted print statement
print(f'{result:.5f}')
```
Calculated value: 6.27644

```python
# import scipy.integrate.trapezoid

# set up x and y arrays for the gaussian
x = np.linspace(-1, 1, 100)
y = mygauss(x, mean, sigma)

# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
result1 = integrate.trapezoid(y, x)

# print your result and the expected answer in a formatted print statement
print(f'{result1:.5f}')
```
Calculated value: 0.68267

### Part 5: Monte Carlo Integration
- Using Monte Carlo Method to calculate the area of the semicircle. 
```python
def mcintegrate(x, y, size, visualize=False):
  '''
  Creates a plot that shows the function being integrated with a black solid line, the points that fall below the function as blue circles,
  the points that fall above the function as red circles, and a title that reports the area.

  Parameter:
  x
  y
  size (nsteps)
  visualize = False

  Return:
  The x's above the black line and the x's below the black line (for further calculations)
  '''
  xmin = np.min(x)
  xmax = np.max(x)

  ymin = np.min(y)
  ymax = np.max(y)
  xrandom = np.random.uniform(xmin, xmax, size)
  yrandom = np.random.uniform(ymin, ymax, size)

  ycircle = mycircle(xrandom, r=2)
  mask = yrandom < ycircle



  if visualize == True:
    plt.scatter(xrandom[mask], yrandom[mask], c='blue')
    plt.scatter(xrandom[~mask], yrandom[~mask], c='red')
    plt.plot(x, y, c='black')
    plt.title(f'The area of the circle is {circle_area:.5f}')


  return xrandom[mask], xrandom[~mask]
```

 -Running Monte Carlo Integration Function
```python
# your code to calculate the area of a half circle using monte carlo
xmin = -2
xmax = 2
ymin = 0
ymax = 2
size = 10000
x = np.linspace(-2, 2, 100)
y = mycircle(x, r=2)

xr, nxr = mcintegrate(x,y,size, visualize=True)
area = (ymax-ymin)*(xmax-xmin)
proportion = len(xr)/(len(xr) + len(nxr))
circle_area = area*proportion
```
![image](https://github.com/user-attachments/assets/9000a4e7-d9ff-4a93-91e8-7ac8747d8e43)


Trapezoid Rule provides good accuracy but depends on step size.

Built-in SciPy integrators provide reliable results with minimal effort.

Monte Carlo Integration offers a visual and alternative approach for integration, particularly useful for irregular functions.

All methods has their own advantages, and gave really accurate results for the area of the semicircle with radius 2. 
