The `Depthmap` object shown the previous tutorial controls the shape of the world. In this tutorial, we will show how to use this object to create a unique shape for your world!

## Introduction to Noise

**If you already understand noise, you can skip this section**

Gradient Noise is the base of most world generation, as it provides a pseudorandom yet smooth curve which can represent the shape of the terrain. The noise can be visually represented as a graph, where black indicates the lowest value, and white the highest value.

![](https://raw.githubusercontent.com/valoeghese/WorldComet/master/wikiImages/noise1.png)