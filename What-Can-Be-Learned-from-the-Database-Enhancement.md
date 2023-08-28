## What can we learn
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
   * One can gather that this is correlated and probably causal with the population of the cities, similar to the high incidence of shootings on the coast and the lack of shootings in the Midwest

Additionally, we are able to zoom in with the Google Maps Window, allowing us to experience the exact location the incident occurred. This can help someone understand the environment, and material surroundings of the incident. Here is a screenshot of the Walter Rossler Company Massacre with the info window showing the details of the incident:

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/00dd577a-a157-4478-8679-39587dc761b1)

In this case, we can see the shooter worked with metal and was angry at the company. In the image where the marker is, we can see a massive complex of power stations and energy centers, one of which was probably where the perpetrator worked. 

This ability to visualize and see the exact setting of where a shooting happened gives a lot of information. This enhancement is great as a teaching and learning tool for people who are unfamiliar with the location trends of mass shootings and it provides an opportunity to self-teach through exploration. The enhancement focuses specifically on location, however, it goes very deep in the information it provides. With the interactive map, one can see a general, satellite view of shooting locations across the US, they can see the view with regional and state labels, then they can zoom in as much as they want all the way down to the street-level and all of the shootings have a unique summary detailing the context of the incident. The interactive map enables users to gain insights at varying levels of detail, fostering a richer understanding of shooting incidents' geographical trends and their relationship with population density and urbanization.


## Reflection

While I was initially very anxious about starting milestone 4 because of the open nature of the project, after I got to work on it and got the environment set up, I really began enjoying the project. Working with the PHP, Javascript and the Google Maps API library was very fun because it was completely new to me and I essentially had to learn it as I went. At each stage of development, I actually wanted to add more and more functionality. When I first started the interactive map, I thought doing the info windows would be too much and that showing the locations on the map and showing their name when hovered over was enough, however, I'm really glad I implemented it because I feel like without it the project would have lost a lot and felt like something was missing. I learned a lot about web servers, config files, ports, an obviously PHP and JS while building this project and I am very proud of the program and my documentation. 