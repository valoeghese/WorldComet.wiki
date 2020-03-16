A WorldType in WorldComet is made up of three parts:
- the generator name _(the name by which minecraft will know our world type)_
- the chunk generator _(this is where the world generation takes place)_
- the set of biomes _(used in calculating things such as available structures)_

Since the world generation takes place in the chunk generator, we will start with creating the world comet chunk generator:

# Creating a WorldComet Chunk Generator

## Part 1: Generator Settings

The generator settings contains the basic world gen settings for the chunk generator, such as the sea level, and whether to use vanilla carving (such as vanilla caves).

Like most world comet world generation objects, `GeneratorSettings` is created via a builder.

```java
GeneratorSettings settings = GeneratorSettings.builder()
    .seaLevel(80) // set sea level to 80 in this world
    .build();
```

## Part 2: Surface Provider

Surfaces in WorldComet function like a Biome does in the vanilla game, however a surface does not neccesarily affect the height and scale of the world, and can correspond to multiple different biomes, and multiple surfaces can be represented by the same biome. In essence, a Surface in WorldComet gives you similar functionality to a Biome, however you can use either vanilla or modded biomes to represent your surface, allowing for mods which are compatible with vanilla clients.