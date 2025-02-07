# Goal of the lab:
The goal of this lab was to introduce the basic plotting and visualization functions that we will use throughout the semester. The main tool that we used for plotting functions and data was matplotlib.

# Overview:
We first did a warm up problem to practice making and using functions, and then we did plotting problems. 

### Function:
We learned the modulo operator and did the function problem below. {br}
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
We learned how to download a sample dataset using wget, how to read it using np.loadtxt, and then we plotted the data using plt.plot and plt.scatter. {br}
The data file contained temperature and magnitude data for a sample of stars.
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



