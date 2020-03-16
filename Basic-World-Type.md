A WorldType in WorldComet is made up of three parts:
- the generator name _(the name by which minecraft will know our world type)_
- the chunk generator _(this is where the world generation takes place)_
- the set of biomes _(used in calculating things such as available structures)_

Since the world generation takes place in the chunk generator, we will start with creating the world comet chunk generator:

# Creating a WorldComet Chunk Generator

## Part 1: Generator Settings

The generator settings contains the basic world gen settings for the chunk generator, such as the sea level, and whether to use vanilla carving (such as vanilla caves).

Like many world comet world generation objects, `GeneratorSettings` is created via a builder.

```java
GeneratorSettings settings = GeneratorSettings.builder()
    .seaLevel(80) // set sea level to 80 in this world
    .build();
```

## Part 2: Surface Provider Factory

The WorldComet chunk generator requires a factory which takes the world seed and returns the surface provider.

Surfaces in WorldComet function like a Biome does in vanilla Minecraft, however the independence of Surfaces from Biomes means that modders can choose to create a mod which can be run server side with vanilla, if they so wish.

The Surface Provider is an object which provides the surface for a specific position and the world gen height. Custom surface providers can be created by making a class which implements `SurfaceProvider`, however, there are two default surface providers: `FractalSurfaceProvider`, which allows you to place surfaces similar to how vanilla places biomes in the overworld. And `SingleSurfaceProvider`, which creates a surface provider of a single surface.

For the purpose of this first tutorial being simpler, we will be using a `SingleSurfaceProvider` with the default surface:

```java
LongFunction<SurfaceProvider> surfaceProviderFactory = SingleSurfaceProvider.factoryOf(Surface.DEFAULT);
```

## Part 3: World Decorator

