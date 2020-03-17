The `Depthmap` object shown the previous tutorial controls the shape of the world. In this tutorial, we will show how to use this object to create a unique shape for your world!

## Noise

**If you already understand noise, you can skip this section**

Gradient Noise is the base of most world generation, as it provides a pseudorandom yet smooth curve which can represent the shape of the terrain. The noise can be visually represented as a graph, where black indicates the lowest value, and white the highest value.

![](https://raw.githubusercontent.com/valoeghese/WorldComet/master/wikiImages/noise1.png)

The output of the noise algorithm can be altered by scaling the inputs (frequency/stretch) and directly scaling the output (amplitude).

![](https://raw.githubusercontent.com/valoeghese/WorldComet/master/wikiImages/noise2.png)

Additionally, you can layer multiple noise algorithms (octaves) on top of each other to add more detail

![](https://raw.githubusercontent.com/valoeghese/WorldComet/master/wikiImages/noise3.png)

# Creating custom Terrain Shape in WorldComet
## Noise with WorldComet

The noise built in to WorldComet is Opensimplex Noise by K.JPG, however you can use alternative noise implementations specific to your project with world comet just as easily as using the built in Open Simplex Noise!

The two available noise classes in WorldComet are `OpenSimplexNoise` and `OctaveOpenSimplexNoise`. We will use `OctaveOpenSimplexNoise` in this example.

There are multiple constructors for OctaveOpenSimplexNoise. We will be using the one which takes 5 arguments in this example. These are the arguments of the said noise constructor, with example values:

```java
new OctaveOpenSimplexNoise(
    new Random(), // <rand>: the random instance to provide the seeds for the noise generators in this octave generator
    3, // <octaves>: the number of octaves, i.e. how many noise generators will contribute to the overall result. Each subsequent octave is scaled down half and has half the amplitude of the previous noise generator.
    200.0, // <spread>: the spread (i.e. inverse frequency) of the noise generator. This can be thought of as the distance between the 'seed points' of the main noise sampler of this octave noise generator
    60.0, // <amplitudeHigh>: the amplitude of the noise when it generates above 0. With 60.0, the noise can generate up to a maximum value of 60 height offset
    20.0 // <amplitudeLow>: the amplitude of the noise when it generates below 0. With 20.0, the noise can generate up to a minimum value of -20 height offset
)
```

Note that this constructor allows you to have a different height variation for generated noise values below 0 than above 0

## Base Height

The `Depthmap` object shapes the world by returning the height in blocks for any given position.

The chunk generator takes a `LongFunction<Depthmap>` factory object which takes the seed and returns a depthmap.
The basic template for this is:
```java
LongFunction<Depthmap> depthmapFactory = seed -> Depthmap.builder()
    .build();
```

The methods you call in the builder define the terrain shape that the Depthmap will create.

The first method is `baseHeight`, which is the base height to which all other height offsets will be added.
For the example we will use a base height of 70.

```java
LongFunction<Depthmap> depthmapFactory = seed -> Depthmap.builder()
    .baseHeight(70)
    .build();
```

## Heightmaps

Noise, as mentioned above, is typically used as the method of calculating the height offset. The functional interface `HeightmapFunction` is used to take the 2D `x, z` coordinates and return the height offset in blocks. It also matches the signature of the 2D `sample` method on `OctaveOpenSimplexNoise`, and so a method reference to the sample method on your created OctaveOpenSimplexNoise can be used as a HeightmapFunction (though you can make custom HeightmapFunctions if this does not suit your needs).

The method used to add a `HeightmapFunction` to the `Depthmap` object is `addHeightmap`. Therefore, to integrate our noise generator as a heightmap in the Depthmap object, we can do this (using the world seed as the Random seed for the noise generator):

```java
LongFunction<Depthmap> depthmapFactory = seed -> Depthmap.builder()
    .baseHeight(70)
    .addHeightmap(
        new OctaveOpenSimplexNoise(
            new Random(seed),
            3,
            200.0,
            60.0,
            20.0
        )::sample
    )
    .build();
```

## Depthmaps

Depthmaps (the namesake for the `Depthmap` object, not to be confused therewith) are similar to heightmaps, but operate in a 3D space, and the values are linearly interpolated to reduce the number of noise calculations necessary.

Since Depthmaps operate in a 3D space (taking x, y, z, and returning a height offset), they can be used to create floating islands, overhangs, arches, and other 3D structures! For example, if the overall calculated height from the heightmaps, depthmaps, and base height is 100 around y = 90, but 50 around y = 70, a blob of terrain will generate with an air gap below.

Depthmaps are specified to the `Depthmap` object with the `DepthmapFunction`. It takes three ints: x, y, z and returns the height offset in blocks.