The `Depthmap` object shown the previous tutorial controls the shape of the world. In this tutorial, we will show how to use this object to create a unique shape for your world!

## Noise

**If you already understand noise, you can skip this section**

Gradient Noise is the base of most world generation, as it provides a pseudorandom yet smooth curve which can represent the shape of the terrain. The noise can be visually represented as a graph, where black indicates the lowest value, and white the highest value.

![](https://raw.githubusercontent.com/valoeghese/WorldComet/master/wikiImages/noise1.png)

The output of the noise algorithm can be altered by scaling the inputs (frequency/stretch) and directly scaling the output (amplitude).

![](https://raw.githubusercontent.com/valoeghese/WorldComet/master/wikiImages/noise2.png)

Additionally, you can layer multiple noise algorithms (octaves) on top of each other to add more detail!

![](https://raw.githubusercontent.com/valoeghese/WorldComet/master/wikiImages/noise3.png)

# Creating custom Terrain Shape in WorldComet
## Noise with WorldComet

The noise built in to WorldComet is Open Simplex Noise by K.JPG, however you can use alternative noise implementations specific to your project with world comet just as easily as using the built in Open Simplex Noise!