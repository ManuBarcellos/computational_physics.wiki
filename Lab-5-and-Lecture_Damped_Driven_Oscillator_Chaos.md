# Lab 5:
## Goal
This lab focuses on modeling the motion of a mass oscillating on a spring using numerical methods. We will visualize data, derive the analytic solution, and compare it with numerical solutions obtained using the Euler and Euler-Cromer methods.
## Overview
- Part 1: Visualize Data and Determine Analytic Solution

-- Plot data of a mass oscillating on a spring.

-- Determine the analytic solution: $𝑥(𝑡)=𝐴𝑐𝑜𝑠(𝜔𝑡−𝜙)$.

- Part 2: Model Motion with the Euler Method

-- Implement the Euler method to numerically solve the motion.

-- Compare the numerical solution with the analytic solution.

-- Plot energy as a function of time to observe energy conservation.

- Part 3: Model Motion with the Euler-Cromer Method

-- Implement the Euler-Cromer method to improve accuracy.

-- Compare with both the Euler and analytic solutions.

-- Plot energy over time to analyze stability.

### Part 1: Visualize Data and Plot Solution for Simple Harmonic Oscillator

- Step 1: Import Data into Colab

We used wget to fetch data from GitHub and processed it:
```python
!pip install wget
import wget

!wget https://raw.githubusercontent.com/rfinn/computational_physics/refs/heads/main/data/shm_mass_spring_good.csv

# use astropy to read in your data file
from astropy.io import ascii
data = ascii.read("shm_mass_spring_good.csv",delimiter=',')

# save the time and position data
time = data["Time(s)"]
position = data["Position(m)"]
velocity = data["Velocity(m/s)"]
# subtract the mean of the position from the position
position1 = position - np.mean(position)
```

- Step 2: Plot Position vs Time 

We plotted the position vs time, so we could visualize the data better.
```python
# code to plot your position vs time data here
plt.plot(time, position1)
plt.xlabel('Time(s)')
plt.ylabel('Position(m)')
```
![image](https://github.com/user-attachments/assets/fe1c9893-7bbd-4930-b377-0da8d99b4009)

- Step 3: Determine Parameters of Analytic Solution

-- Amplitude (A): Peak value of the position.

--Period (T): Time to complete one oscillation.

```python
A = 0.043
T = 0.75
omega = 2 * np.pi / T
```

- Step 4: Plot Data and Analytic Solution

We defined a function for the analytic solution:
```python
# write a function to calculate the position of the SHO
# input = A, omega, phi, t
# return = position
def pos(A, omega, phi, t):
  '''This function takes as input the amplitude, omega, phi and t, and return the position of the mass'''

  position = A * np.cos((omega*t) - phi)

  return position
```

Using trial and error, we set $\phi = -\frac{\pi}{4}$ and plotted:
```python
phi = -np.pi/4

# enter your code to plot your data and analytic solution
# be sure to use your function
position2 = pos(A, omega, phi, time)

plt.plot(time, position1, 'ro', label = 'Data solution')
plt.plot(time, position2, label = 'Analytic solution')
plt.xlabel('Time(s)')
plt.ylabel('Position(m)')
plt.legend()
```
![image](https://github.com/user-attachments/assets/38468608-6991-4b38-a505-4c998011d470)

### Part 2: Model Motion with the Euler Method

- Step 1: Acceleration Function

Using Hooke's law, we defined:
```python
# acceleration function here
# write the multi-line comment at the beginning
def acceleration(k, m, x):
  """
  description: calculates the acceleration using Hooke's law

  parameters: spring constant (k), mass (m), displacement from equilibrium (x)

  return: acceleration
  """
  acceleration = -k * x / m
  return acceleration
```

- Step 2: Initialize Arrays

We defined the initialized function to initialize the arrays.
```python
# write your initialize function
# be sure to include your multi-line comment string

def initialize(x0, v0, tmax, dt):
  """
  description: calculates the number of time steps, creates the time, position and velocity arrays,
  and sets the first value of the position and velocity array

  parameters: initial position (x0), initial velocity (v0), total time (tmax), and time step (dt)

  return: time, position and velocity arrays
  """
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)
  position[0] = x0
  velocity[0] = v0
  return (time, position, velocity)
```

- Step 3: Implement Euler Method

We defined the calculate function using the Euler method
```python
# write your calculate function here
def calculate(time, position, velocity, k, m, dt):
  """
  description: calculates the position and velocity as a function of time using the Euler method.

  parameters: time array, position array, velocity array, spring constant(k), mass(m), time step(dt)

  return: time, position and velocity arrays
  """
  for i in range(1, len(time)):
    position[i] = position[i - 1] + velocity[i - 1] * dt
    velocity[i] = velocity[i - 1] + acceleration(k, m, position[i - 1]) * dt
    time[i] = time[i - 1] + dt

  return(position, velocity, time)
```

- Step 4: Run Simulation and Plot Results

We wrote our main program, where we defined the initial values, called the initialize and calculate functions, and also plotted the position vs time and the analytic solution from part 1. 

```python
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = 0.03
vx0 = -0.32

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.043
m = 0.150
k = (omega**2)*m

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = T*5


# call initialize
t, p, v = initialize(x0, vx0, tmax, dt)


# call calculate
pc, vc, tc = calculate(t, p, v, k, m, dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize = (8,6))
plt.plot(tc, pc, label = 'mass on the spring')


# overplot your analytic solution from Part 1
plt.plot(time, position2, label = 'analytic solution')
plt.xlabel('Time(s)')
plt.ylabel('Position(m)')
plt.legend()
```
![image](https://github.com/user-attachments/assets/4b2cac00-82f8-43a8-a7e6-248f69cd49cb)

- Step 5: Energy Conservation

We calculated the total energy and plotted the energy vs time graph.
```python
# Your plot of energy vs time here
energy = ((1/2)*m*(vc**2)) + ((1/2)*k*(pc**2))
plt.plot(tc, energy)
plt.xlabel('Time(s)')
plt.ylabel('Energy(joules)')
```
![image](https://github.com/user-attachments/assets/decacef5-aff6-4f03-9aa9-c83eb767db9d)

--Does the Euler method conserve energy?

--No, it introduces numerical damping or growth, leading to an incorrect total energy over time. This makes it unsuitable for modeling oscillatory motion accurately.

### Part 3: Model Motion with the Euler-Cromer Method

- Step 1: Implement Euler-Cromer Method

The Euler-Cromer method updates velocity before position, improving stability.
```python
# your euler_cromer_calculate

def euler_cromer_calculate(time, position, velocity, k, m, dt):
  """
  description: calculates the position and velocity as a function of time using the Euler method.

  parameters: time array, position array, velocity array, spring constant(k), mass(m), time step(dt)

  return: time, position and velocity arrays
  """
  for i in range(1, len(time)):
    velocity[i] = velocity[i - 1] + acceleration(k, m, position[i - 1]) * dt
    position[i] = position[i - 1] + velocity[i] * dt
    time[i] = time[i - 1] + dt

  return(position, velocity, time)
```

- Step 2: Run Simulation and Plot Results

We wrote our main program, where we defined the initial values, called the euler_cromer_calculate function, and also plotted the position vs time from Euler and Euler-cromer. 
```python
# copy your main function cell from above
# call euler_cromer_calculate instead of calculate

# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = 0.03
vx0 = -0.32

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.043
m = 0.150
k = (omega**2)*m

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = T*5

pc1, vc1, tc1 = euler_cromer_calculate(t, p, v, k, m, dt)


plt.plot(tc1, pc1,'ko', label = 'Euler-Cromer')
plt.plot(tc, pc, 'r*', label = 'Euler')
plt.xlabel('Time(s)')
plt.ylabel('Position(m)')
plt.legend()
```
![image](https://github.com/user-attachments/assets/d889cede-2466-4761-9646-31beed432599)

- Step 3: Energy Conservation Comparison

We calculated energy using the new variables, and plotted the energy vs time graph from Euler and Euler-cromer. 
```python
# copy your total energy vs time plot from above
# but plot the output from the Euler-Cromer solution here

# Your plot of energy vs time here
energy1 = ((1/2)*m*(vc1**2)) + ((1/2)*k*(pc1**2))
plt.plot(tc1, energy1, label = 'Euler-Cromer')
plt.plot(tc, energy, label = 'Euler')
plt.xlabel('Time(s)')
plt.ylabel('Energy(joules)')
plt.legend()
```
![image](https://github.com/user-attachments/assets/fe9d27bb-2064-4b76-b6f9-b9cbabc3e2a1)

-- Euler vs. Euler-Cromer: The Euler method updates position and velocity separately, leading to energy drift. The Euler-Cromer method updates velocity first, ensuring better energy conservation.

-- Energy Conservation: The Euler-Cromer method conserves energy, maintaining a stable total energy over time, making it more suitable for modeling oscillatory motion.

- Step 4: Velocity vs Position Plot

We plotted the velocity vs position plot using the Euler-cromer method
```python
plt.scatter(pc1, vc1, c=tc1)
plt.xlabel('Position(m)')
plt.ylabel('Velocity(m/s)')
```
![image](https://github.com/user-attachments/assets/4aab9bb0-2da0-4857-b505-d59754c88cf3)

-- The plot shows an elliptical shape because the motion is periodic, with velocity changing as the position oscillates. This shape represents the continuous exchange between kinetic and potential energy in simple harmonic motion.


# Lecture: Damped and Driven Motion and Chaos
## Overview
This lecture explores the behavior of damped and driven oscillatory systems, focusing on the motion of a mass-spring system and a pendulum under different conditions. We analyze how damping and external driving forces influence the motion, leading to periodic or chaotic behavior.

### Part 1: Euler-Cromer Method for Simple Harmonic Oscillator with Damping
Equation of Motion

- Step 1: Acceleration Function

We implemented a function to compute acceleration, incorporating damping effects.
```python
# acceleration function here
# write the multi-line comment at the beginning
def acceleration(omega, x, q=0, vx=0):
  """
  description: calculates acceleration

  parameters: angular frequency (omega), displacement from equilibrium (x), damping parameter (q), and velocity in the x direction (vx)

  return: acceleration


  """
  # your code here
  acceleration = -((k/m)*x)-(q*vx))

  return acceleration
```

- Step 2: Initialize Arrays

Arrays for time, position, and velocity were created and initialized. (Same function from Lab 5 / Part 2 / Step 2)
```python
# write your initialize function
# be sure to include your multi-line comment string

def initialize(x0, v0, tmax, dt):
  """
  description: calculates the number of time steps, creates the time, position and velocity arrays,
  and sets the first value of the position and velocity array

  parameters: initial position (x0), initial velocity (v0), total time (tmax), and time step (dt)

  return: time, position and velocity arrays
  """
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)
  position[0] = x0
  velocity[0] = v0
  return (time, position, velocity)
```

- Step 3: Euler-Cromer Calculation

The Euler-Cromer method was applied to update velocity before position, improving numerical stability. (Same function as Lab 5 / Part 3 / Step 1)
```python
# write your calculate function here
def euler_cromer_calculate(time, position, velocity, omega, dt, q=0, FD=0, omegaD=0):
  """
  description: calculates the position and velocity as a function of time using the Euler method.

  parameters: time array, position array, velocity array, spring constant(k), mass(m), time step(dt)

  return: time, position and velocity arrays
  """
  for i in range(1, len(time)):
    velocity[i] = velocity[i - 1] + acceleration(omega, position[i - 1], q=q, vx=velocity[i-1], FD=FD, omegaD=omegaD, t=time[i-1]) * dt
    position[i] = position[i - 1] + velocity[i] * dt
    time[i] = time[i - 1] + dt

  return(time, position, velocity)
```

- Step 4: Running the Simulation

We wrote our main program by entering the parameters given, calling the initialize and calculate functions, and plotting the results testing different values of q to produced underdamped, critically damped, and over dampled motion.

```python
# enter parameters from above
A = .05
m = 1
k = 1
x0 = A
vx0 = 0
phi = 0
# calculate omega from k and m
omega = np.sqrt(k/m)
# calculate the period from omega
T = 2*np.pi/omega
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 3x the period
tmax = 3*T

# create figure and set the figure size to (10,4)
plt.figure(figsize=(10,4))

# adjust spacing between subplots
plt.subplots_adjust(wspace=.3)


# choose 3 different values of q to create the damping scenarios shown above
qvals = [0, 0.5, 2, 5]
for myq in qvals:
  # call initialize
  time, position, velocity = initialize(x0, vx0, tmax, dt)

  # call calculate
  timec, positionc, velocityc = euler_cromer_calculate(time, position, velocity, omega, dt, q=myq)


  plt.subplot(1,2,1)
  # plot position versus time
  plt.plot(timec, positionc, label = f'q= {(myq):.1f}')

  plt.subplot(1,2,2)
  # plot velocity vs position - the phase space diagram
  plt.plot(positionc, velocityc, label = f'q= {(myq):.1f}')

plt.subplot(1,2,1)
# overplot your analytic solution from Part 1
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic,xeqn,ls='--',lw=3,label='Analytic Solution')


# label axes for subplot(1,2,1) using 16 point font
plt.xlabel('Time(s)', fontsize = 16)
plt.ylabel('Position(m)', fontsize = 16)

# add a title and legend for suplot(1,2,1)
plt.title('SHO with Damping')
plt.legend()

plt.subplot(1,2,2)
# label axes for subplot(1,2,2) using 16 point font
plt.xlabel('Position(m)', fontsize = 16)
plt.ylabel('Velocity(m/s)', fontsize = 16)
# add a title (Phase Space Diagram) and legend for suplot(1,2,2)
plt.title('Phase Space Diagram')
plt.legend()
```
![image](https://github.com/user-attachments/assets/5929f626-b0f7-45b0-890b-b9255a4f33c5)

### Part 2: Damped and Driven Mass on a Spring

- Step 1: Updating the Acceleration Function

The acceleration function was modified to include the driving force parameters
```python
# acceleration function here
# write the multi-line comment at the beginning
def acceleration(omega, x, q=0, vx=0, FD=0, omegaD=0, t=0):
  """
  description: calculates acceleration

  parameters: angular frequency (omega), displacement from equilibrium (x), damping parameter (q), and velocity in the x direction (vx)

  return: acceleration


  """
  # your code here
  acceleration = -((k/m)*x)-(q*vx)+(FD*np.sin(omegaD*t))

  return acceleration
```

- Step 2: Running the Simulation

Same approach as Part 1, Step 4
```python
# enter the parameters listed above
# set the amplitude, mass and spring constant
A = .05
m = 1
k = 1
# set the initial conditions to easy values
x0 = A
vx0 = 0
phi = 0

# calculate omega from k and m
omega = np.sqrt(k/m)
# calculate the period from omega
T = (2*np.pi)/omega

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 15x the period
tmax = 15*T

# add a figure with a figsize = (10,4)
plt.figure(figsize=(10,4))

# adjust the spacing between plots
plt.subplots_adjust(wspace=.3)

# use q = 0.5 while we vary the values of FD
myq = 0.5

# set the frequency of the damping force, OmegaD, to 1/3 of the
# natural frequency omega
OmegaD = 1/3*omega

# create a list of values to loop over
FDlist = [0, 0.5, 1.2]
for FD in FDlist:
  # call initialize and save returned arrays as t, x, and v
  t, x, v = initialize(x0, vx0, tmax, dt)


  # call calculate
  tc, xc, vc = euler_cromer_calculate(t, x, v, omega, dt, q=myq, FD=FD, omegaD=OmegaD)



  plt.subplot(1,2, 1)
  # plot position versus time, label each plot with value of q and FD
  plt.plot(tc, xc, label = f'q= {(myq):.1f}, FD={(FD):.1f}')


  plt.subplot(1,2,2)
  # plot velocity vs position to create a phase-space diagram
  # label each plot with value of q and FD
  plt.plot(xc, vc, label = f'q= {(myq):.1f}, FD={(FD):.1f}')



# overplot your analytic solution from Part 1
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic,xeqn,ls='--',lw=1,label='Analytic Solution')

# add legend, labels and title for the left plot
plt.legend()
plt.xlabel('Time(s)', fontsize = 16)
plt.ylabel('Position(m)', fontsize = 16)
plt.title('SHO with Damping')



plt.subplot(1,2,2)
# add legend, labels and title for the right plot
plt.legend()
plt.xlabel('Time(s)', fontsize = 16)
plt.ylabel('Position(m)', fontsize = 16)
plt.title('Phase Space Diagram')
```
![image](https://github.com/user-attachments/assets/8c0d2af5-ebbd-4e5e-b185-827d29e6de09)

### Part 3: Damped and Driven Pendulum

- Part 1: Acceleration Function for the Pendulum

A new function, accelerationP, was created to handle angular motion.
```python
# your accelerationP function here
def accelerationP(omega, theta, q=0, vx=0, FD=0, omegaD=0, t=0):
  """
  description: calculates acceleration

  parameters: angular frequency (omega), displacement from equilibrium (x), damping parameter (q), and velocity in the x direction (vx)

  return: acceleration


  """
  # your code here
  accelerationP = -((k/m))*np.sin(theta)-(q*vx)+(FD*np.sin(omegaD*t))

  return accelerationP
```

- Step 2:  Euler-Cromer Calculation for the Pendulum

The Euler-Cromer method was adapted to handle pendulum motion, including conditions to keep $\theta$ within the range $- \pi$ to $\pi$.
```python
# your calculateP function here

def euler_cromer_calculateP(t, x, v, omega, dt, q=0, FD=0, omegaD=0):
  """
  description: calculates the position and velocity as a function of time using the Euler method.

  parameters: time array, position array, velocity array, spring constant(k), mass(m), time step(dt)

  return: time, position and velocity arrays
  """
  for i in range(1, len(t)):
    t[i] = t[i - 1] + dt
    v[i] = v[i - 1] + accelerationP(omega, x[i - 1], q=q, vx=v[i-1], FD=FD, omegaD=omegaD, t=t[i-1]) * dt
    x[i] = x[i - 1] + v[i] * dt


    if (x[i] > np.pi):
      x[i] = x[i] - 2*np.pi
    if (x[i] < -np.pi):
      x[i] = x[i] + 2*np.pi


  return(t, x, v)
```

- Step 3: Running the Simulation

```python
# your main code here

# parameters from above
# initial conditions for the pendulum
theta0 = np.pi/6
omega0 = 0

# parameters of the pendulum
g = 9.8
l = 9.8
omega = np.sqrt(g/l)


# calculate period T from omega
T = (2*np.pi)/omega

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 10x the period
tmax = 10*T

# we will use a damping constant of 0.5 and explore the impact of
# different driving forces
myq = 0.5

# we set the frequency of the driving force to 2/3 of the natural frequency
OmegaD = 2/3*omega

###   PLOTTING
# make a figure with figsize=(10,4)
plt.figure(figsize=(10,4))

# adjust spacing between plots
plt.subplots_adjust(wspace=.3)


# calculate the result for the following damping forces
FDlist = [0, 0.5, 1.2]


# loop over values of FD
for FD in FDlist:
  # call initialize
  tp, xp, vp = initialize(theta0, omega0, tmax, dt)

  # call calculateP
  tpc, xpc, vpc = euler_cromer_calculateP(tp, xp, vp, omega, dt, q=myq, FD=FD, omegaD=OmegaD)


  plt.subplot(1,2,1)
  # plot position versus time in plt.subplot(1,2,1)
  plt.plot(tpc, xpc, label = f'q= {(myq):.1f}, FD={(FD):.1f}')


  plt.subplot(1,2,2)
  # plot velocity vs position in plt.subplot(1,2,2)
  plt.plot(xpc, vpc, label = f'q= {(myq):.1f}, FD={(FD):.1f}')

# overplot your analytic solution
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)

# label axes for subplot(1,2,1) using 16 point font
plt.legend()
plt.xlabel('Time(s)', fontsize = 16)
plt.ylabel('Position(m)', fontsize = 16)
plt.title('Damped and Driven Pendulum')

# add a title and legend for suplot(1,2,1)

plt.subplot(1,2,2)
# label axes for subplot(1,2,2) using 16 point font
plt.xlabel('Position(m)', fontsize = 16)
plt.ylabel('Velocity(m/s)', fontsize = 16)

# add a title (Phase Space Diagram) and legend for suplot(1,2,2)
plt.title('Phase Space Diagram')
plt.legend()
```
![image](https://github.com/user-attachments/assets/93a42695-d150-4eeb-8912-4803bfe518b8)

### Conclusion:
Damped Mass-Spring System: The motion varied based on the damping constant. With small damping, the mass oscillated with decreasing amplitude. With large damping, the mass returned to equilibrium without oscillating.

Driven Pendulum Motion:

-- With a small driving force, the motion was periodic and regular.

-- With moderate driving, motion remained periodic but was more complex.

-- With a high driving force, the motion became chaotic, highly sensitive to initial conditions, and never exactly repeated.

This lecture demonstrated how external forces and damping influence oscillatory systems, leading to, sometimes, an unpredictable behavior.