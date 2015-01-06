## Hertzsprung–Russell visualisation 
### by George Goultidis
UvA, Minor Programming

**Summary:**

The Hertzsprung–Russell (H-R) diagram is a scatter graph of stars showing the relationship between the stars' absolute magnitudes or luminosities versus their spectral types or classifications and effective temperatures. Graphs of absolute magnitudes vs spectral types are mainly for observed stars, while graphs of luminosities vs effective temperature are mostly used for simulated, theoretical, predictions.

I will be using theoretical data and following the astronomical tradition will make a log-log graph with ascending values of luminosities on the y-axis and descending values of effective temperatures on the x-axis. Depending on their positioning on the graph, the user will be able to also read the star's approximate radius. A later goal is to also provide size encoding that is directly correlated to the radius of the stars as well.

The second stage of the project will be to introduce animation on the graph, having stars moving and changing size, as they evolve in time. The last step, would be to enable the user to select one or multiple stars and be presented with their path on the graph as they evolve.

**Features exposed to the end user, problem solved for the user:**

The user will be able to read the luminosities, effective temperature and size of 30 till 80 stars, while being able to also deduce the type of stars (e.g. main sequence, giant, supergiant, subgiant, white dwarf ...) and possibly their spectral types (encoded by colour). The users will also be able to follow the stellar evolution of star(s) of his choosing by seeing the track those star(s) make on the graph

**A preliminary picture of what the graph will look like:**
![Picture from wikipedia](https://github.com/ggoultidis/HR-diagram/blob/master/Hertzsprung-Russel_StarData.png)

(Picture from wikipedia)

**Sort of data sets and data sources needed, getting the data into the right form:**
Ideally, I would like to have theoretical data of luminosity, eff. temperature, radius and mass of up to 200 stars from a cluster. I would also like to have these data from as many points in time as possible (not much more than 100, though) for the  stellar evolution animation.
