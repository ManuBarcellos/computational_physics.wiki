## Goal:
This lab explores the seismic impact of the 1985 Mexico City earthquake. Although the epicenter was nearly 300 km away, the region's soil conditions amplified the surface waves, causing devastating damage, especially to buildings between 6 and 15 stories tall. The objective of this lab is to analyze real seismic data using Fourier transforms, identify dominant frequencies in seismic waves, compare these to the natural frequencies of buildings, and recommend construction safety improvements.

## Overview
### Part 1: Earthquakes from 1984-1986
- We used wget to retrieve a CSV file of earthquake data and then loaded it using astropy.table:
```python
# your code here to pull file with wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv

# your code to read in the file
from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')
equakes
latitude = equakes['latitude']
longitude = equakes['longitude']
mag = equakes['mag']
```

- We plotted latitude vs. longitude and scaled color by magnitude:
```python
# your code here
plt.scatter(longitude, latitude, c=mag, label = 'magnitude')
plt.legend()
```

![image](https://github.com/user-attachments/assets/84732334-0f88-4e21-8c73-30fea2b56824)

Earthquakes are concentrated in narrow zones corresponding to tectonic boundaries, not evenly distributed.

- We examined the distribution of earthquake magnitudes:
```python
# plot histogram of magnitudes
mybins = np.arange(2,8.5,0.5)
plt.hist(mag, bins=mybins)
plt.yscale('log')

total = np.where(mag > 2.5)
eight = np.where(mag == 8)
fraction = len(mag[eight])/len(mag[total])
fraction
print(f"Fraction of earthquakes with magnitude 8: {fraction:.6f}")
print(f"Percentage of earthquakes with magnitude 8: {fraction*100:.6f} %")
```

![image](https://github.com/user-attachments/assets/7da24c0f-f773-42fb-89d4-449572bc5e53)

Earthquakes with magnitude 8 are extremely rare, about 0.01%.

### Part 2: Analyzing the Seismic Waves
- We downloaded and loaded the seismograph data for the Mexico City earthquake:
```python
# your code to grab the file using wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv

# your code to read in the file use Table.read
equake = Table.read('mex1985_waveform.csv')

# print the table so you can see the names of the columns
equake

accel = equake['accel']
vel = equake['vel']
displ = equake['displ']
time = equake['time']
```

- We plotted acceleration, velocity, and displacement versus time:
```python
# plot the amplitude of acceleration, velocity, and displacement versus time
plt.subplot(3,1,1)
plt.subplots_adjust(wspace=0.3, hspace=0.5)
plt.plot(time, accel)
plt.xlabel('Time (s)')
plt.ylabel('Acceleration (m/s^2)')
#plt.xlim(50, 60)

plt.subplot(3,1,2)
plt.plot(time, vel)
plt.xlabel('Time (s)')
plt.ylabel('Velocity (m/s)')

plt.subplot(3,1,3)
plt.plot(time, displ)
plt.xlabel('Time (s)')
plt.ylabel('Displacement (m)')
```

![image](https://github.com/user-attachments/assets/dc228634-b140-41ef-a805-d7365a162304)

Oscillations are visible, with a period around 2 seconds.

- We calculated and plotted the Fourier spectrum of all three signals:
```python
# your code to calculate fft here
A = np.fft.rfft(accel)
V = np.fft.rfft(vel)
D = np.fft.rfft(displ)

N = len(time)
dt = time[1] - time[0]

freq = np.fft.rfftfreq(N, d = dt)

xmin = 0
xmax = 2

PA = np.abs(A)
PV = np.abs(V)
PD = np.abs(D)

plt.subplot(3, 1, 1)
plt.plot(freq, PA)

plt.subplot(3, 1, 2)
plt.plot(freq, PV)

plt.subplot(3, 1, 3)
plt.plot(freq, PD)

dominant_idx = np.argmax(PA)
dominant_freq = freq[dominant_idx]

print(f'The max amplitude occurs at {dominant_freq:.2f} Hz')

threshold = 0.5 * np.max(PA)
dominant_rangea = freq[PA > threshold]
print(f"Dominant frequency range: {dominant_rangea[0]:.2f} Hz to {dominant_rangea[-1]:.2f} Hz")

dominant_idx = np.argmax(PV)
dominant_freq = freq[dominant_idx]

print(f'The max amplitude occurs at {dominant_freq:.2f} Hz')

threshold = 0.5 * np.max(PV)
dominant_rangev = freq[PV > threshold]
print(f"Dominant frequency range: {dominant_rangev[0]:.2f} Hz to {dominant_rangev[-1]:.2f} Hz")

dominant_idx = np.argmax(PD)
dominant_freq = freq[dominant_idx]

print(f'The max amplitude occurs at {dominant_freq:.2f} Hz')

threshold = 0.5 * np.max(PD)
dominant_ranged = freq[PD > threshold]
print(f"Dominant frequency range: {dominant_ranged[0]:.2f} Hz to {dominant_ranged[-1]:.2f} Hz")

period_range = 1 / np.array([dominant_rangea[-1], dominant_rangea[0]])
print(f"Corresponding period range: {period_range[0]:.2f}s to {period_range[1]:.2f}s")
```

![image](https://github.com/user-attachments/assets/5dbace78-aaea-438d-958b-d302d7821050)

The max amplitude accured at 0.49 Hz. The range that the amplitudes are large is from 0.36 Hz to 0.52 Hz.

The frequency where the max amplitude occurs (dominant frequency) is the same for acceleration, velocity and displacement (at 0.49 Hz), but the range varies. Dominant frequency range for acceleration: 0.36 Hz to 0.52 Hz. Dominant frequency range for velocity: 0.36 Hz to 0.51 Hz. Dominant frequency range for displacement: 0.07 Hz to 0.51 Hz

The corresponding period range for acceleretion is from 1.92s to 2.77s

### Part 3: Recommending Changes in Construction Practices
- We used the period relation to find the number of stories a building would have if it resonated with a 0.5 Hz seismic wave (2 seconds period):
```python
Nstories = 10/0.5
print(f'The size of the building that would resonate is: {Nstories:.1f}')
```

The building size that would resonate for a similar earthquake (1985, Mexico) would be 20 stories.

To minimize risk, I recommend updating the building code to discourage new construction in the height around 20 stories, unless advanced seismic design techniques are used. Additionally, existing buildings in this range should be prioritized for seismic retrofitting.


