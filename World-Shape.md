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

The two available noise classes in WorldComet are `OpenSimplexNoise` and `OctaveOpenSimplexNoise`. We will use `OctaveOpenSimplexNoise` in this example.

There are multiple constructors for OctaveOpenSimplexNoise. We will be using the one which takes 4 arguments in this example. These are the arguments of the said noise constructor:
```java
new OctaveOpenSimplexNoise(
    new Random(), // the random instance to provide the seeds for the noise generators in this octave generator
    3, // the number of octaves, i.e. how many noise generators will contribute to the overall result. Each subsequent octave is scaled down half and has half the amplitude of the previous noise generator.
    360.0, // the spread (i.e. inverse frequency) of the noise generator. This can be thought of as the distance between the 'seed points' of the main noise sampler of this octave noise generator
    60.0 // the amplitude of the noise. The resulting noise will be normalised between `[-amplitude, amplitude]`
)
```

## Heightmaps

The `Depthmap` object shapes the world by returning the height for any given position.

Noise, as mentioned above, is typically used as the method of calculating the height. The functional interface `HeightmapFunction` is used to take the 2D `x, z` coordinates and return the height. It also matches the signature of the 2D `sample` method on `OctaveOpenSimplexNoise`, and so a method reference to the sample method on your created OctaveOpenSimplexNoise can be used as a HeightmapFunction (though you can make custom HeightmapFunctions if this does not suit your needs).