## Goal:
The goal of this lab is to understand how random processes underlie diffusion and Brownian motion by simulating random walks in one and two dimensions. We explored how position evolves over time, analyzed the scaling laws, and visualized the stochastic paths and behavior of particles.

## Overview:
### Part 0: Random Numbers
We started by generating random numbers and simulating dice rolls to understand the behavior of discrete random distributions.

- We defined a function that simulates 10, 100, and 1000 die rolls, then plotted histograms of the outcomes.
```python
# your function rolldie here
def rolldie():
  '''
  Doesn't take any input but returns a number from one to six with 3 diferent sizes (10, 100, and 1000)
  '''
  x = np.random.randint(1, 7, size=10)
  y = np.random.randint(1, 7, size=100)
  z = np.random.randint(1, 7, size=1000)
  return x, y, z

# call your function and make your plot here
x, y, z = rolldie()

plt.figure(figsize=(10,6))
plt.subplots_adjust(hspace = 0.4, wspace = 0.4)

plt.subplot(1,3,1)
plt.hist(x, bins = np.arange(1,8), edgecolor = 'black')
plt.title('10 Rolls')

plt.subplot(1,3,2)
plt.hist(y, bins = np.arange(1,8), edgecolor = 'black')
plt.title('100 Rolls')

plt.subplot(1,3,3)
plt.hist(z, bins = np.arange(1,8), edgecolor = 'black')
plt.title('1000 Rolls')
```
![image](https://github.com/user-attachments/assets/533c459d-73b8-440c-93a6-deba692bef55)

As the number of rolls increases, the distribution becomes more uniform.

### Part 1: Random Walkers in One Dimension
- a) Random Walker Function

Simulated a walker taking steps left or right based on random chance.
```python
# Your randomwalker function here
def randomwalker(Nsteps = 100, stepsize = 1):
  '''
  Calculate the position of a random walker for Nsteps
  
  Parameters:
  Nsteps = 100
  stepsize = 1

  Return:
  xarr (position array)
  '''
  xarr = np.zeros(Nsteps)

  for i in range(1, Nsteps):
    rand = np.random.random()
    if rand < 0.5:
      xarr[i] = xarr[i-1] - stepsize
    else:
      xarr[i] = xarr[i-1] + stepsize

  return xarr
```

- b) Two Random Walkers
```python
# your code and graph here
walker1 = randomwalker(Nsteps = 100, stepsize = 1)
walker2 = randomwalker(Nsteps = 100, stepsize = 1)

plt.figure(figsize = (10,6))
plt.plot(walker1, marker='d', color = 'r', label = 'Walker 1')
plt.plot(walker2, marker='o', color = 'b', label = 'Walker 2')
plt.xlabel('Steps')
plt.ylabel('Position')
plt.legend()
```
![image](https://github.com/user-attachments/assets/16ded173-c594-4e15-971b-697029510270)

- c) Calculate the mean square distance for a large ensemble of walkers

Calculated and plotted the average squared distance over 500 walkers
```python
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum = np.zeros(Nsteps)

# create a loop to call your function 500 times (or Nwalkers times)
for i in range(Nwalkers):
  x = randomwalker(Nsteps = 100, stepsize = 1)

# after each call, square the x values that are returned and add them to xsum
  xsq_sum += x**2

# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave = xsq_sum/Nwalkers


# create a plot of xsq_ave versus the number of steps.
plt.figure()
plt.plot(np.arange(Nsteps), xsq_ave, label = 'xsq_ave vs steps')


# fit a polynomial to your data
coeffs = np.polyfit(np.arange(Nsteps), xsq_ave, 1)
poly = np.poly1d(coeffs)


# plot the best-fit polynomial with the data
plt.plot(np.arange(Nsteps), poly(np.arange(Nsteps)), label = 'Line of best fit')
plt.xlabel('Steps')
plt.ylabel('Mean-square-distance')
plt.legend()

print(coeffs)
```
![image](https://github.com/user-attachments/assets/1fb23e90-d988-4a89-bcfd-cd49aa440c47)

Best-fit slope is proportional to step size squared.

Best-fit function: y = 0.938x + 0.043 (Average of the slope is around 1)

- d) The Relationship between the step size and best-fit slope

Repeated for step sizes 2, 3, and 4:

Step Size | Slope

1 | 0.98

2 | 4.17

3 | 8.69

4 | 16.5

The slope scales as the square of the step size, and the root-mean-square distance scales with the square root of time.

### Part 2: Random Walk in 2D
We simulated a particle moving randomly in a 2D plane
```python
# write a function randomwalker2d here
def randomwalker2d(Nsteps = 100, stepsize = 1):
  '''
  Calculate the position of a random walker for Nsteps in 2D
  
  Parameters:
  Nsteps = 100
  stepsize = 1

  Return:
  xarr (x position array)
  yarr (y position array)
  '''
  xarr = np.zeros(Nsteps)
  yarr = np.zeros(Nsteps)

  for i in range(0, Nsteps-1):
    theta = 2*np.pi*np.random.random()
    x = np.cos(theta)*stepsize
    y = np.sin(theta)*stepsize
    xarr[i+1] = xarr[i] + x
    yarr[i+1] = yarr[i] + y

  return xarr, yarr

# create a test for your randomwalker2d function and plot the resulting (x,y) positions
x, y = randomwalker2d(Nsteps = 100, stepsize = 1)
plt.plot(x, y)
plt.xlabel('X position')
plt.ylabel('Y position')
```
![image](https://github.com/user-attachments/assets/284a5edf-882f-445a-8208-fa9bcd15b349)

### Part 3: Brownian Motion
We simulated Brownian motion by confining the walker in a square box and redrawing steps if they would exit the boundary

```python
# Your code here

def brownian(Nsteps = 100, stepsize = 1):
  '''
  '''
  xarr = np.zeros(Nsteps)
  yarr = np.zeros(Nsteps)

  for i in range(0, Nsteps-1):
    theta = np.random.randint(0, 2*np.pi)
    x = np.cos(theta)*stepsize
    y = np.sin(theta)*stepsize
    xnew = xarr[i] + x
    ynew = yarr[i] + y

    while (xnew < -10) | (ynew < -10) | (xnew > 10) | (ynew > 10):
      theta = np.random.randint(0, 2*np.pi)
      x = np.cos(theta)*stepsize
      y = np.sin(theta)*stepsize
      xnew = xarr[i] + x
      ynew = yarr[i] + y

    xarr[i+1] = xarr[i] + x
    yarr[i+1] = yarr[i] + y


  return xarr, yarr

# plot the (x,y) position of the particle using 100 steps
x, y = brownian(Nsteps = 100, stepsize = 1)
plt.plot(x, y)
```
![image](https://github.com/user-attachments/assets/9ed32f24-ea49-40be-bb8e-85a1627c3734)


- For 1000 steps:
```python
# plot the (x,y) position of the particle using 1000 steps
x, y = brownian(Nsteps = 1000, stepsize = 1)
plt.plot(x, y)
```
![image](https://github.com/user-attachments/assets/2dceb6ab-3bed-483e-aed6-c5f30be65cae)


### Part 4: Animate your Brownian Motion!

Using matplotlib.animation, we animated the Brownian path and added a line to show the path that the particle travels.

```python
from matplotlib.animation import FuncAnimation
from matplotlib import rc

# ANIMATION CODE
# number of steps of random walker
nsteps = 100
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in


# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
xrand, yrand = brownian(Nsteps = 1000, stepsize = 1)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(-L, L), ylim=(-L,L))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'ro', markersize=20)
line, = ax.plot([], [], '-',c='red', markersize=20)

# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    line.set_data([], [])
    return point,

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    xpos = [xrand[i]]
    ypos = [yrand[i]]
    point.set_data(xpos, ypos)
    line.set_data(xrand[0:i], yrand[0:i])
    return point,

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=True)

# We need this so it doesn't draw an extra figure
plt.close()

# Run the animation here
rc('animation', html='jshtml')
anim_walker
```

![image](https://github.com/user-attachments/assets/48564fbf-c9d6-4184-a132-f22ef8696d91)
