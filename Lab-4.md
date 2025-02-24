## Goal:
The goal of this lab is to use the Euler method to model the motion of a projectile under the influence of gravity and air resistance. By simulating the stepwise changes in position and velocity, we aim to analyze how air resistance affects projectile motion, compare the theoretical and simulated trajectories, and determine how launch angle influences the range of the projectile.

## Overview:
This lab explores two-dimensional projectile motion with air resistance using the Euler method, a numerical technique to model systems that change over time. By stepping forward in small time intervals, we approximate the projectile's trajectory and investigate the effects of air resistance on motion.

* Part 1: Initializing <br>
We started by setting up the motion of a cannonball with the following parameters:

```python
# enter the mass, radius of cannon ball
m = 19 # what is a good value for the mass of a cannon ball
r = 0.085 #radius of cannon ball

# enter acceleration
g = -9.8

# enter initial conditions
theta0_deg = 30 # degrees
v0 = 700. #m/s for a cannon ball
# convert angle to radians - numpy functions need angle in radians!
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# calculate the initial x and y velocities
v0x = v0 * np.cos(theta0)
v0y = v0 * np.sin(theta0)

# enter time step dt
dt = 1
```

* Part 2: Air Resistance <br> 
We determined the force of air resistance $B_2 = \frac{1}{2} \times C \times \rho \times A$, where:

C is the drag coefficient

$\rho$ is the air density at sea level

A is the cross-sectional area of the cannonball

```python
# calculate B2 here and save it as myB2
C = 0.5
rho = 1.225
A = np.pi*r**2
myB2 = C * rho * A / 2
```

* Part 3: Calculating Acceleration <br>
We calculated the acceleration components of the projectile considering the effects of air resistance. We separately determine the vertical and horizontal acceleration, factoring in the opposing drag force and gravitational pull.

Vertical acceleration:
```python
# write your function to calculate the vertical acceleration
def v_a(v, vy, m, B2):
  '''This function takes as input the speed of the cannon, the velocity in the y direction, the mass, and the coefficient of quadratic drag term,
  and it returns the acceleration in the y direction'''
  ay = g - (B2/m)*v*vy

  return ay
```

Horizontal acceleration:
```python
# write your function to calculate the horizontal acceleration
def h_a(v, vx, m, B2):
  '''This function takes as input the speed of the cannon, the velocity in the x direction, the mass, and the coefficient of quadratic drag term,
  and it returns the acceleration in the x direction'''
  ax = -(B2/m)*v*vx

  return ax
```

* Part 4: Stopping Condition <br>
We stopped the simulation when the y-position falls below zero, indicating the projectile has hit the ground.

```python
# write your calculate function to compute the Euler solution for position and velocity
# NOTE: this function will initialize the x/y position and velocities as empty lists

def calculate(x0, y0, v0x, v0y, dt, m, B2):
  x = [x0]
  y = [y0]
  vx = [v0x]
  vy = [v0y]
  t = [0]
  i = 1
  while(y[i-1] >= 0):
    x.append(x[i-1] + vx[i-1]*dt)
    y.append(y[i-1] + vy[i-1]*dt)

    v = np.sqrt(vx[i-1]**2 + vy[i-1]**2)

    vx.append(vx[i-1] + h_a(v, vx[i-1], m, B2)*dt)
    vy.append(vy[i-1] + v_a(v, vy[i-1], m, B2)*dt)
    t.append(t[i-1] + dt)

    i = i + 1

  return x, y, vx, vy, t
```

* Part 5: Calling the function <br>
We called the function to simulate the motion.

```python
# Call your function to run the calculation
x_pos, y_pos, v_x, v_y, time = calculate(x0, y0, v0x, v0y, dt, m, myB2)
```

* Part 6: Plotting the Results <br>
We visualized the computed trajectory of the cannonball by plotting its position over time. This allows us to analyze how air resistance influences the motion compared to an ideal projectile.
```python
# plot your results
plt.plot(x_pos, y_pos, 'mo')
plt.title('Cannon ball trajectory')
plt.xlabel('X position')
plt.ylabel('Y position')
```

![image](https://github.com/user-attachments/assets/0de0ce0c-6851-4b10-b289-7c146ec34e65)

* Part 7: Exploring Range <br>
We compared different launch angles by looping through values from 15 $\degree$ to 90 $\degree$. 

```python
theta0_deg = np.arange(15,90,15)
theta0 = np.radians(theta0_deg)
for i in theta0:
  v0x = v0 * np.cos(i)
  v0y = v0 * np.sin(i)
  x_pos, y_pos, v_x, v_y, time = calculate(x0, y0, v0x, v0y, dt, m, myB2)
  plt.scatter(x_pos, y_pos, label = f'Angle of: {np.degrees(i):.0f} degrees')
  plt.xlabel('X position')
  plt.ylabel('Y position')
  plt.legend()
  plt.title('Cannon ball trajectory with different launching angle')
```

![image](https://github.com/user-attachments/assets/2aa26d55-6d35-4a24-a27e-10d376213faa)


We analyzed how the range of the projectile varies with the initial launch angle and compare trajectories with and without air resistance. By looping through different angles, we can observe how air resistance alters the optimal launch angle and affects the overall distance traveled. <br>
With air resistance, the maximum range occurs at around 30 $\degree$. At 15 $\degree$ and 45 $\degree$, the projectile reaches roughly the same range, although the 15° trajectory stays lower while the 45 $\degree$ trajectory goes higher. For angles greater than 30 $\degree$, the range decreases due to increased drag effects. In contrast, without air resistance, the range follows a symmetric pattern, peaking at 45 $\degree$.
