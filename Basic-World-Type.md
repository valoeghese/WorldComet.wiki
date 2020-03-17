All example code should run at mod initialisation.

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

## Part 2: Depthmap Factory

A Depthmap Factory is the `LongFunction<Depthmap> argument. It takes the world seed and returns a depthmap. This is used for controlling the shape of the world.

For now we will use a base height equal to our sea level (80) and a basic two octave heightmap with spread of 60 and amplitude (height variation up and down) of 40.

```java
LongFunction<Depthmap> depthmapFactory = seed -> Depthmap.builder()
    .baseHeight(80)
    .addHeightmap(new OctaveOpenSimplexNoise(
            new Random(seed), // random generator from seed
            2, // 2 octaves of noise
            60.0, // spread of 60
            20.0 // amplitude of 20
        )::sample // reference to the 2d sample method matches the signature of HeightmapFunction
    )
    .build();
```

## Part 3: Surface Provider Factory

The WorldComet chunk generator requires a factory which takes the world seed and returns the surface provider.

Surfaces in WorldComet function like a Biome does in vanilla Minecraft, however the independence of Surfaces from Biomes means that modders can choose to create a mod which can be run server side with vanilla, if they so wish.

The Surface Provider is an object which provides the surface for a specific position and the world gen height. Custom surface providers can be created by making a class which implements `SurfaceProvider`, however, there are two default surface providers: `FractalSurfaceProvider`, which allows you to place surfaces similar to how vanilla places biomes in the overworld. And `SingleSurfaceProvider`, which creates a surface provider of a single surface.

For the purpose of this first tutorial being simpler, we will be using a `SingleSurfaceProvider` with the default surface:

```java
LongFunction<SurfaceProvider> surfaceProviderFactory = SingleSurfaceProvider.factoryOf(Surface.DEFAULT);
```

## Part 4: World Populator

The World Populator is the WorldComet object which defines how the chunk generator should populate/decorate the world. Populating the world includes (but is not limited to) adding ores, trees, lakes, structures, and custom caves (vanilla, however, does its caves at a different stage of generation).

The World Populator is created via a builder, and the method `addPopulator` is called on the builder each time you wish to add a populator. Vanilla's features can be turned into WorldComet populators though the various factory methods in `FeaturePopulator`. Additionally, the feature populator of a stronghold is already provided by WorldComet under `FeaturePopulator.STRONGHOLD`.

Populators will run in the order you add them to the world populator.

If you add a vanilla structure as a `FeaturePopulator`, you also need to enable that structure via the `enableStructure` method in the world populator builder.

For our example chunk generator, we will use a world populator with strongholds and vanilla oak trees.

```java
WorldPopulator worldPopulator = WorldDecorator.builder()
    .addPopulator(FeaturePopulator.STRONGHOLD) // add stronghold
    .enableStructure(Feature.STRONGHOLD, StructureGenSettings.vanillaSettings())
    .addPopulator(FeaturePopulator.of(
        Feature.NORMAL_TREE.configure(DefaultBiomeFeatures.OAK_TREE_CONFIG), // vanilla oak tree
        Decorator.COUNT_EXTRA_HEIGHTMAP.configure(new CountExtraChanceDecoratorConfig(2, 0.1f, 1)) // 2 vanilla oak trees per chunk, with a 10% chance for an extra one
    )
    .build();
```

## Part 5: Putting it All Together

Now that we have our **Generator Settings**, **Depthmap Factory**, **SurfaceProvider Factory**, and **WorldPopulator**, we can combine them together to create the world comet chunk generator!

```java
WorldCometChunkGeneratorType<?> chunkGeneratorType = WorldComet.createChunkGeneratorType(settings, depthmapFactory, surfaceProviderFactory, populator);
```

You should also register your chunk generator type to vanilla (though you may choose to skip this step in order to trick fabric into letting fabric clients without your mod connect to a server without your mod).

```java
Registry.register(Registry.CHUNK_GENERATOR_TYPE, "mymod:chunk_generator", chunkGeneratorType);
```

# Creating a WorldComet world type

Now that we have created our chunk generator, we can use that to create the world type.

World Types are **not** namespaced, so you need to make sure you give it a unique name. We will call our world type `example_world_type` as an example.

For the set of biomes used in calculations, we will provide a set of all the possible biomes the surfaces in our chunk generator can give us. In this case, it is `Biomes.PLAINS` and `Biomes.OCEAN`, since those are the biomes that `Surface.DEFAULT` can be represented by.

Thus our code for creating a world type looks like this:
```java
WorldType<?> worldType = WorldComet.createWorldType("example_world_type", chunkGeneratorType, ImmutableSet.of(Biomes.PLAINS, Biomes.OCEAN));
```

**Congratulations! You should now have successfully created a fully-functional WorldComet world type!**

[**Next Tutorial ->**](https://github.com/valoeghese/WorldComet/wiki/World-Shape)

## Final Note: Translation Keys

You may notice that your world type in the options screen is the name, prefixed with `generator.`. This is the language key, and the default value can be set in your `en_us.json`, with subsequent overrides in the specific language jsons (such as `de_de.json` for German.

```json
{
  "generator.example_world_type": "Example World Type"
}
```