# Goal of the lab:
The goal of this lab was to introduce the basic plotting and visualization functions that we will use throughout the semester. The main tool that we used for plotting functions and data was matplotlib.

# Overview:
We first did a warm up problem to practice making and using functions, and then we did plotting problems. 

### Function:
We learned the modulo operator and did the function problem below. <br>
EX: Write a function called oddeven that:takes in an integer, prints out "that's odd..." if the number is odd, prints out "even steven" if the number is even, and returns a warning statement if the user enters something other than an integer.

```pyton
def oddeven(number):
  if number % 2 == 0:
    print("even steven")
  elif number % 2 != 0:
    print("that's odd...")
  elif number != int:
    print('please enter an integer')
```

### Reading in data from a file and plotting it:
We learned how to download a sample dataset using wget, how to read it using np.loadtxt, and then we plotted the data using plt.plot and plt.scatter. <br>
The data file contained temperature and magnitude data for a sample of stars. <br>
Plotting using plt.plot:
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt

star_data = np.loadtxt('stars.txt')

# set the first column equal to temp in Kelvin
temp = star_data[:,0]

# set the second column equal to magnitude
mag = star_data[:,1]

# open a figure
plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
# plot the points using blue stars
# set alpha=.2 so you can see the points better
plt.plot(temp, mag, "b*", alpha=0.2)

# limit the x range uto (0,13000) using plt.xlim()
plt.xlim(0, 13000)

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel('Temperature (Kelvin)')
plt.ylabel('Magnitude')


# the sequence in the lower left is white dwarfs

# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(8000, 16, 'White dwarfs')

# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
plt.text(5000, -2, 'Giants')
```
![image](https://github.com/user-attachments/assets/85be71aa-489d-47f0-b410-43638c3e5834)


Plotting using plt.scatter:
```phyton
# plot again using the scatter plot command,
# and color code by the temperature of the star
# note that c=mycolor is how you add color to the scatter plot.

plt.figure(figsize=(7,6))
plt.scatter(temp, mag, c = temp)

# limit the x range uto (0,13000) using plt.xlim()
plt.xlim(0, 13000)

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel('Temperature (Kelvin)')
plt.ylabel('Magnitude')


# the sequence in the lower left is white dwarfs

# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(8000, 16.2, 'White dwarfs')

# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
plt.text(5000, -2, 'Giants')
```

![image](https://github.com/user-attachments/assets/e017505c-7b6b-46de-abe3-74b4ec8b54b8)

### Polar Plot:
We learned how to a polar plot, and also how to show sine and cosine of theta. 
```python
# create an array of radial values, r, that range from 0 to 2 with 200 steps
r = np.linspace(0, 2, 200)

# create an array of angles, theta, that is 2*np.pi*r
theta = 2*np.pi*r

# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
![image](https://github.com/user-attachments/assets/56a601f8-bf6f-4cc1-ba3a-5484693d7d60)

### Displaying an image:
We used matplotlib's image module to display a jpg image.
```python
myimage = image.imread("Siena_Obs_3.jpg")

plt.imshow(myimage)
```

### Fitting a Straight Line to Data:
We learned how to fit a line to the data using np.polyfit, and how to plot the best-fit line with the data.
```python
# Read in the data using np.loadtxt
data = np.loadtxt('millikan.txt')

# set the first column equal to frequence in hertz
freq = data[:,0]

# set the second column equal to voltage in volts.
volt = data[:,1]

#Fit a line to the data using np.polyfit
c = np.polyfit(freq, volt, 1)

xline = np.linspace(min(freq),max(freq),100)
yline = np.polyval(c,xline)
plt.plot(freq, volt, 'bo')
plt.plot(xline, yline, 'red')

print(f'plancks constant = {c[0] * 1.6*10**(-19)}')
print(f'work function = {c[1]}')
```
![image](https://github.com/user-attachments/assets/099588d8-51f1-4996-8908-4cdc6ae5a27e)

### Histogram of Data:
We generated 100 random values that were drawn from a Gaussian distribution, and we then plotted the values in a histogram.

```python
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# add code to plot a solid vertical line at the average
# you can pick the color, but it should be different from the histogram
# use plt.axvline()
plt.axvline(np.mean(gauss_values), color = 'red')

# add code to plot dotted vertical lines at
# you can pick the color, but it should be different from the histogram
# average + std
# average - std
plt.axvline(np.mean(gauss_values)+ np.std(gauss_values), ls = '--', color = 'black')
plt.axvline(np.mean(gauss_values)- np.std(gauss_values), ls = '--', color = 'black')
```
![image](https://github.com/user-attachments/assets/2af176da-95d7-49ab-ba3c-3b954627eecf)

### Multipanel Plot:
We created a plot with 4 panel - two columns and two rows using plt.subplot. The panels were: 𝑠𝑖𝑛(𝜃)  vs.  𝜃  in the first, 𝑐𝑜𝑠(𝜃)  vs.  𝜃  in the second, 𝑡𝑎𝑛(𝜃)  vs.  𝜃  in the third, and all three functions together in the fourth panel.
```python
theta = np.linspace(0, 2*np.pi, 100)

# 1
plt.subplot(2,2,1)
plt.plot(theta, np.sin(theta))

# 2
plt.subplot(2,2,2)
plt.plot(theta, np.cos(theta))

# 3
plt.subplot(2,2,3)
plt.plot(theta, np.tan(theta))

# 4
plt.subplot(2,2,4)
plt.plot(theta, np.sin(theta), 'black')
plt.plot(theta, np.cos(theta), 'green')
plt.plot(theta, np.tan(theta))
```
![image](https://github.com/user-attachments/assets/890c99f5-5da8-4d6b-a78e-3ad9f77e466b)
