# Visualizing data
## Using D3

In order to visualize the other group's data we used D3.js. Looking through the examples, we decided that a bubble chart is an interesting way of representing this data because it's animated and fun to mess with. We initially went with a pie chart but it wasn't dynamic enough and probably not the most interesting way of representing relative quantities. 

## Implementation

We simply made a new page called visualization.html and passed our data to it through Flask and Jinja. Most of the code was taken from the D3 gallery and we just replaced the data with our own that was calculated in Python (mainly because Python is way easier). We spent about two hours working on an issue where the script would just hang, and it wasn't immediately apparent why. There was no documentation to speak of so we had no idea what was going on, but we eventually figured out from a random comment that it would just hang if it couldn't draw all the circles. Since our data had 26 elements, we had to significantly reduce the radii of the circles in order for them all to fit. The end result probably has circles that are too small and with too little variance in the sizes but that's the best we could do with what we were given.