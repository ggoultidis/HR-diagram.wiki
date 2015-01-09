## Hertzsprung–Russell visualisation of theoretical star-cluster evolution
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

In practice, after talking to Ylva Gotberg (UvA) I will be getting around 50 stars of 20 till 40 solar masses (of which 25 part of binary systems) and 20000 points in time.

**What separate parts of the application can be defined (decomposing the problem) and how these should work together:**

All 4 variables(luminosity, eff. temperature, radius and mass) change in the animation so it is imperative  
that the change is smooth and well synced with the potential drawing of path.

**How the platform will facilitate creating this visualisation, and what external components (APIs) you need to make certain features possible:**

The code will mainly be in JavaScript with some addition of HTLM5 and CSS3. I expect extensive use of the d3 library.

**Potential problems that may arise during development and what possibilities you have to overcome these:**

I do not expect problems from the static version, as I have done d3 scatter plots before. The only thing that changes is the fine tuning of all variables. The tricky part is the animation. Having it run smoothly, with all variable changes in sync and start/stop and draw paths on demand, will be slightly harder. I hope to overcome potential problems by making the most out of the help from the assistants together with extensive reading on d3 and the occasional youtube tutorial. 

**Short review of similar visualisations in terms of features and possibly technical aspects:**

http://bl.ocks.org/mbostock/3887118
shows  the basics of a static scatter graph with only position encoding.

http://jsfiddle.net/47TtN/18/
has some very basic animation based on position changing.

Both visualisations are made with d3.

### Design document

**Minimum viable product:**
Everything discussed above would be the minimum viable product. That includes the HR diagram static visualisation, the animation (with stat/pause) and the line drawing.

Extra optional(in descending priority): 

1. Lines denoting equal radius on the diagram (one for each order of magnitude)

2. A menu where you can select the stars you want to see.

3. Getting characteristics of stars as they evolve on the side of the diagram. This includes mass, volume, period (for binary), composition and phase.

4. Diagram of Composition profile (Y-axis: element percentage, X-axis: Mass, animation over time)
 