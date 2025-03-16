## Goal:
The goal of this lab is to model the motion of a planet orbiting a star using numerical methods. We started by simulating Earth's orbit around the Sun but writing the code in a way that can be adapted for other two-body systems. Our units are Astronomical Units (AU) for distance and years for time, assuming the Sun is fixed at the center.

## Overview:

### Part 1: Initialize Function
We created a function to initialize time, position, and velocity arrays.
```python
# write your initialize function here
def initialize(x0, y0, v0x, v0y, tmax, dt):
  """
  Creates time, xposition, yposition, xvelocity, and yvelocity arrays

  Parameters:
  initial x position (x0)
  initial y position (y0)
  initial x velocity (v0x)
  initial y velocity (v0y)
  total time (tmax)
  time step (dt)

  Returns:
  time array (tarr)
  x position array (xarr)
  y position array (yarr)
  x velocity array (vxarr)
  y velocity array (vyarr)
  """
  nsteps = int(tmax/dt)
  tarr = np.zeros(nsteps)
  xarr = np.zeros(nsteps)
  yarr = np.zeros(nsteps)
  vxarr = np.zeros(nsteps)
  vyarr = np.zeros(nsteps)
  xarr[0] = x0
  yarr[0] = y0
  vxarr[0] = v0x
  vyarr[0] = v0y

  return (tarr, xarr, yarr, vxarr, vyarr)
```

### Part 2: Distance Function

We defined a function to compute the distance between the planet and the Sun.
```python
# write your distance function here
def distance(x, y):
  """
  Calculates the distance between the Earth(or another planet) and Sun

  Parameters:
  x position (x)
  y position (y)

  Returns:
  distance (r)
  """
  r = np.sqrt(x**2 + y**2)

  return r
```

### Part 3: Calculate function

We defined the calculate function to update time, velocity and position using either the Euler or Euler-Cromer method.
```python
# write your calculate function
def calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer=0):
  """
  Calculates xvelocity, yvelocity, time, xposition, and yposition using the euler and euler-cromer method

  Parameters:
  time array (tarr)
  x position array (xarr)
  y position array (yarr)
  x velocity array (vxarr)
  y velocity array (vyarr)
  time step (dt)
  cromer (optional argument)


  Returns:
  time array (tarr)
  x position array (xarr)
  y position array (yarr)
  x velocity array (vxarr)
  y velocity array (vyarr)
  """
  GMs = 4 * (np.pi)**2

  for i in range(0, len(yarr)-1):
    ax = GMs * xarr[i] / (distance(xarr[i], yarr[i]))**3
    ay = GMs * yarr[i] / (distance(xarr[i], yarr[i]))**3
    vxarr[i+1] = vxarr[i] - ax * dt
    vyarr[i+1] = vyarr[i] - ay * dt
    tarr[i+1] = tarr[i] + dt

    if cromer == True:
      xarr[i+1] = xarr[i] + vxarr[i+1]*dt
      yarr[i+1] = yarr[i] + vyarr[i+1]*dt
    if cromer == False:
      xarr[i+1] = xarr[i] + vxarr[i]*dt
      yarr[i+1] = yarr[i] + vyarr[i]*dt

  return (tarr, xarr, yarr, vxarr, vyarr)
```

### Part 4: Make plots function
We defined a function to visualize the orbit and changes over time.
```python
# write your make_plots function here
def make_plots(tarr, xarr, yarr, vxarr, vyarr):
  """
  Plots y vs x in the first plot,
  xarr, yarr, and the radius vs time in the second plot,
  and vxarr, vyarr, and the magnitude of the total velocity vs time in the third plot

  Parameters:
  time array (tarr)
  x position array (xarr)
  y position array (yarr)
  x velocity array (vxarr)
  y velocity array (vyarr)

  Returns:
  Nothing
  """
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1, 3, 1)
  plt.scatter(xarr,yarr,c=tarr,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.plot(0, 0, 'ro')
  plt.xlabel('')
  plt.ylabel('')
  plt.legend()

  plt.subplot(1, 3, 2)
  plt.scatter(tarr, xarr, label = 'x')
  plt.scatter(tarr, yarr, label = 'y')
  r = np.sqrt(xarr**2+yarr**2)
  plt.scatter(tarr, r, label = 'radius')
  plt.legend()

  plt.subplot(1, 3, 3)
  plt.scatter(tarr, vxarr, label = 'x')
  plt.scatter(tarr, vyarr, label = 'y')
  v = np.sqrt(vxarr**2+vyarr**2)
  plt.scatter(tarr, v, label = 'velocity')
  plt.legend()
```

### Part 5: Main function
We created a main function to call the previous functions.
```python
# write your main function here
def main(x0, y0, v0x, v0y, tmax, dt, cromer=True):
  """
  Calls the initialize, calculate and the main functions

  Parameters:
  initial x position (x0)
  initial y position (y0)
  initial x velocity (v0x)
  initial y velocity (v0y)
  total time (tmax)
  time step (dt)
  cromer=True (optional argument)

  Returns:
  time array (tarr)
  x position array (xarr)
  y position array (yarr)
  x velocity array (vxarr)
  y velocity array (vyarr)
  """
  itarr, ixarr, iyarr, ivxarr, ivyarr = initialize(x0, y0, v0x, v0y, tmax, dt)
  ctarr, cxarr, cyarr, cvxarr, cvyarr = calculate(itarr, ixarr, iyarr, ivxarr, ivyarr, dt, cromer=cromer)
  make_plots(ctarr, cxarr, cyarr, cvxarr, cvyarr)

  return (ctarr, cxarr, cyarr, cvxarr, cvyarr)
```

### Part 6: Running the program
We defined the initial values, the time values and called the main function.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01 # time step in years


# call main
mtarr, mxarr, myarr, mvxarr, mvyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```
![image](https://github.com/user-attachments/assets/75beadd2-7b43-40d4-9150-196fee56a334)

- The Earth's orbit is nearly circular.

- The radius and velocity change slightly over time. 

### Part 7: Increasing and Decreasing the initial velocity.
We increased and decreased the initial velocity by one, and then reran main. We also adjusted tmax so that the planet completes at least one full orbit.
```python
# write your code here to increase the initial velocity by one

x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi +1 # initial y velocity in AU/yr
tmax = 1.9 # time in years
dt = 0.01 # time step in years


# call main
mtarr, mxarr, myarr, mvxarr, mvyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```
![image](https://github.com/user-attachments/assets/60679d93-102d-42c7-a847-fd573959028c)

```python
# write code to decrease initial velocity by one
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi - 1 # initial y velocity in AU/yr
tmax = 0.7 # time in years
dt = 0.005 # time step in years


# call main
mtarr, mxarr, myarr, mvxarr, mvyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```
![image](https://github.com/user-attachments/assets/060c76e1-4ebd-4838-bda0-cc9e68b965e6)

- Increasing velocity: The orbit becomes more elliptical, with the sun in the right focus, moving farther from the Sun before returning closer. Speed decreases when farther and increases when closer.

- Decreasing velocity: The orbit again becomes elliptical, with the sun in the left focus, but moves closer to the Sun before returning farther. Speed increases when closer and decreases when farther.

- Kepler’s 1st Law: Results are consistent, as the orbits remain elliptical with the Sun at one focus. Initial velocity and position determine if a planet or other solar system body orbits in a circular or elliptical orbit.

- Kepler’s 2nd Law: The results show that planets move faster when closer to the Sun and slower when farther, matching the law.

### Part 7: Stability of the Orbital Model
We increased the total time to 2, 3, and 4 years.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01# time step in years


# call main
mtarr, mxarr, myarr, mvxarr, mvyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```
![image](https://github.com/user-attachments/assets/2aadebe7-15f0-472c-bfd2-7ae206098de1)

- The orbit stayed stabled, as the points from multiple orbits fell on top of each other.

### Part 8: Euler vs. Euler-Cromer Method
We ran the program again, but using the Euler method, instead of them Euler-Cromer.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01# time step in years


# call main
mtarr, mxarr, myarr, mvxarr, mvyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=False)
```
![image](https://github.com/user-attachments/assets/258188de-ad4b-4f9a-988a-8e14ceb46654)

- The orbit is not stabled 

- The radius increases over time, while the velocity decreases.

- The energy decreases over time, meaning it does not conserve energy.

### Part 9: Adapting the model
We adapted the code to model the motion of mars. 

```python
a = 1.52
e = 0.093

x0 = a*(1+e) # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi * np.sqrt(((1-e)/(a*(1+e)))*(1+(6.6*10**11)/(2*10**23))) # initial y velocity in AU/yr
tmax = 1.88 # time in years
dt = 0.01 # time step in years


# call main
mtarr, mxarr, myarr, mvxarr, mvyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```
![image](https://github.com/user-attachments/assets/9fb2dac0-7d59-4210-9985-b786c2b82677)

- For the model to work, and Mars to complete an entire revolution, we needed to change the tmax from 1 to 1.88 years, which is the period of Mars.