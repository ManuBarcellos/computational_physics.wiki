# Background:
* Ordinary Differential Equations (ODEs):<br>
An ordinary differential equation (ODE) is an equation that involves a function of one independent variable and its derivatives. It describes how a system evolves over time. Solving an ODE means finding a function that satisfies the given rate of change.
* Taylor Expansion:<br>
A Taylor expansion represents a function as an infinite sum of terms derived from its derivatives at a single point. For a function $f(x)$, its Taylor series expansion at $x = a$ is: <br>
$f(x) = f(a) + f'(a)(x-a) + \frac{f''(a)(x-a)^2}{2!} + \frac{f'''(a)(x-a)^3}{3!} ...$ <br>
This is useful because it allows us to approximate complex functions with polynomials, which simplifies calculations.
* Euler Method:<br>
The Euler method is a simple numerical technique to approximate solutions to first-order ODEs of the form:<br>
$\frac{dy}{dt} = f(t,y)$, $y(t_0) = y_0$ <br>
Starting from the initial condition $(t_0,y_0)$, the method computes subsequent values using:<br>
$y_{n+1} = y_n + h \times f(t_n,y_n)$ <br>
where $h$ is the time step size. The Euler method is valuable for solving ODEs where no analytical solution exists, or where numerical approximations are needed for practical applications.

# Lab:
* Goal: <br>
In this lab, we use the Euler method to model how the number of radioactive nuclei decreases over time. While we discuss Uranium-235, this method applies to any radioactive isotope or any system undergoing exponential decay.
* Decay Differential Equation: <br>
The decay of radioactive nuclei follows the equation:<br>
$\frac{dN}{dt} = \frac{-N}{\tau}$ <br>
where: N is the number of surviving nuclei, and \tau$ is the half-life of the nuclei.<br>
The analytical solution is obtained by separating variables and integrating:<br>
$N(t) = N_0e^{\frac{-t}{\tau}}$<br>
Even though we have an exact solution, we will use the Euler method to approximate it numerically.
* Euler Method Approximation: <br>
Using the Taylor expansion, we approximate $N(t)$:<br>
$N(t + \Delta{t}) \approx N(t) + \frac{dN}{dt}\Delta{t}$<br>
Substituting $\frac{dN}{dt} = \frac{-N}{\tau}$, we get:<br>
$N(t + \Delta{t}) \approx N(t) - \frac{N}{\tau}\Delta{t}$

# Implementation:
1. Initialize Arrays:<br>
We first define a function to set up the time and number of nuclei arrays.
```python
def initialize(N0, tau, tmax, dt):
  nsteps = int(tmax / dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return(t, n_nuclei)
```
2. Implement Euler Calculation:<br>
We wrote a function that applies the Euler method to compute the decay process iteratively. Using a loop, the function updates the number of remaining nuclei at each time step.
```python
def calculate(t, n_nuclei, dt, tau):
  for i in range(1, len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return(t, n_nuclei)
```
3. Running the Code:<br>
We initialized the variables and called the functions to compute the numerical approximation. We defined the initial number of nuclei, decay half-life, total time duration, and time step before running the calculation.
```python
# define initial values
N0 = 100
tau = 1
tmax = 5
dt = 0.05

# call initialize function
t, n_nuclei = initialize(N0, tau, tmax, dt)

# call your calculate function
t, n_nuclei = calculate(t, n_nuclei, dt, tau)
```
4. Visualizing the Results: <br>
We plotted the numerical approximation alongside the analytical solution to compare their accuracy. The Euler method's estimated points are plotted with circles, while the exact solution is drawn as a continuous line.
```python
# plot the number of nuclei versus time using black squares
plt.plot(t, n_nuclei, 'ro', label = "calculated solution")

# plot the analytic solution using a solid black line
analytic = N0 * np.exp(-t/tau)
plt.plot(t,analytic, 'black', label = "analytic solution")
plt.legend()
plt.xlabel('Time (s)')
plt.ylabel('Number of Nuclei')
```
![image](https://github.com/user-attachments/assets/b237dbae-908a-4564-b54d-1274fa109798)

The calculated values closely match the analytical solution, confirming the effectiveness of the Euler method for small time steps.

5. Investigating how the timesteps affect the accuracy of the approximation: <br>
We now compared results using different time steps: 0.05 s, 0.2 s, and 0.5 s.
```python
# initialize the arrays
dt = 0.05

# call calculate, and save results to tp05, np05 (time for dt=.05s, number for dt=.05s)
tp05, np05 = initialize(N0, tau, tmax, dt)
tp05, np05 = calculate(tp05, np05, dt, tau)

# initialize the arrays
dt = 0.2

# call calculate, and save results to tp2, np2 (time for dt=.2s, number for dt=.2s)
tp2, np2 = initialize(N0, tau, tmax, dt)
tp2, np2 = calculate(tp2, np2, dt, tau)

# initialize the arrays
dt = 0.5

# call calculate, and save results to tp5, np5 (time for dt=.5s, number for dt=.5s)
tp5, np5 = initialize(N0, tau, tmax, dt)
tp5, np5 = calculate(tp5, np5, dt, tau)
```
```python
# code to plot the 3 different results
plt.plot(tp05, np05, 'ro', label = "dt = 0.05s")
plt.plot(tp2, np2, 'bo', label = "dt = 0.2s")
plt.plot(tp5, np5, 'go', label = "dt = 0.5s")
# code to plot the analytic solution
plt.plot(t,analytic, 'black', label = "analytic solution")
# include a legend
plt.legend()
# label your axes
plt.xlabel('Time (s)')
plt.ylabel('Number of Nuclei')
# add a title
plt.title('Comparison of Euler Approximation with Different Time Steps')
```
![image](https://github.com/user-attachments/assets/c6c327ec-7548-43f6-86eb-6d914c125e6d)

Small time steps (0.05 s) closely follow the analytic curve. Larger time steps (0.2 s, 0.5 s) deviate significantly, showing that accuracy decreases as  increases.<br>
The Euler method effectively models radioactive decay when the time step is small. However, increasing  introduces greater error. This highlights the trade-off between computational efficiency and accuracy in numerical approximations.
