# Visualizing data
## Using D3

In order to visualize the other group's data we used D3.js. We decided that we wanted to show the number of books that were produced by each publisher. Looking through the examples, we decided that a bubble chart is an interesting way of representing this data because it's animated and fun to mess with. We initially went with a pie chart but it wasn't dynamic enough and probably not the most interesting way of representing relative quantities. 

## Implementation

We simply made a new page called visualization.html and passed our data to it through Flask and Jinja. Most of the code was taken from the D3 gallery and we just replaced the data with our own that we got from the templated HTML through Jinja. We spent about two hours working on an issue where the script would just hang, and it wasn't immediately apparent why. There was no documentation to speak of so we had no idea what was going on, but we eventually figured out from a random comment from a user on an example web page that it would just hang if it couldn't fit all the circles on the page. Since our data had 26 elements, we had to reduce the minimum and maximum size of the radii for the bubbles and decrease the selected bubble's radii as well.  This allowed all of the bubbles to fit and the result looks really nice.