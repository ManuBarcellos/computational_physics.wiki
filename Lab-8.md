## Goal:
The goal of this lab is to explore the Fourier transform and understand how complex waveforms can be broken down into simpler sine and cosine components. We’ll sum multiple cosine waves and examine their combination, analyze real-world data like sunspot counts using FFT (Fast Fourier Transform), reconstruct complex signals (like square waves) using sine components, and compare musical instrument sounds through spectral analysis.

## Overview:

### Part 1: Summing cosine functions

- We begin by plotting three individual cosine functions and their sum. Each cosine has a different amplitude, frequency, and phase shift.
```python
# use linspace to set up time array called t
t = np.linspace(0, 4, 100)
omega = [np.pi, 2*np.pi, 4*np.pi]
A = [0.5, 1, 0.75]
phi = [np.pi/2, np.pi, 3*np.pi/2]

# set up the three cosine curves
f1 = A[0] * np.cos(omega[0] * t + phi[0])
f2 = A[1] * np.cos(omega[1] * t + phi[1])
f3 = A[2] * np.cos(omega[2] * t + phi[2])

fsum = f1 + f2 + f3
```

- Plot the individual and summed cosine waves:
```python
# create your graph here
plt.subplots_adjust(hspace = 0.6, wspace = 0.4)
plt.subplot(2, 2, 1)
plt.plot(t, f1)
plt.title('f1 Graph')
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')

plt.subplot(2, 2, 2)
plt.plot(t, f2)
plt.title('f2 Graph')
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')

plt.subplot(2, 2, 3)
plt.plot(t, f3)
plt.title('f3 Graph')
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')

plt.subplot(2, 2, 4)
plt.plot(t, fsum)
plt.title('f1 + f2 + f3 Graph')
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')
```

![image](https://github.com/user-attachments/assets/436f1fb9-2f59-49aa-ad53-89fba9a2d2ba)


### Part 2: Computing the Fourier Transform of the Summed Wave

- 