This front-end Data Visualization and Interaction Enhancement of major shooting incident data from the past 30 years allows for a new way to view and understand the data. One can learn from the map feature as much as their curiosity can guide them!

My first question that the data can answer is 
_What locations appear most for background checks? For shootings? Is there a correlation?_

This one is perfect for our interactive map because we can easily visualize marker density and geospatial relations. Below is a picture of the interactive map zoomed out, with all markers in view. 

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/2f715f7c-a14c-4a2d-81fa-047a94ac3665)

With this visual, we can see certain trends in where the shootings are located.

* Generally the shootings are closer to the coasts
* The shootings appear in clusters, where there is one there are generally more than one. Although this is correlation not causation and is most likely due to population densities
* There are more shootings in-land of the East Coast than in-land of the West Coast; heartland vs Midwest

Because we are using Google Maps' advanced API, the map has a lot of features, including the overlay of labels, allowing us to see even more data. Being able to view shootings by state is something hard to do in our SQL database due to the way the location data was structured. However, with the interactive map, we can see state borders and where shootings occurred:

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/3ebae197-e2e9-473a-ac05-ac64cbaef99a)

With the labeling, one can roughly estimate conclusions of what states shootings occur a lot, and which states they don't. We can also see major cities and markers in relation to those. Here are a few quick observations:

* We can see there are a few states in the Midwest where no shootings appear
* We can see that there are a few cities that have a very high amount of shootings clustered around them, like Chicago, Seattle, San Francisco, and LA. 
   * one can gather that this is correlated and probably causal with the population of the cities, similar to the high incidence of shootings on the coast and the lack of shootings in the midwest