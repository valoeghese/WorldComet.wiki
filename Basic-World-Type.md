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

The World Decorator is the WorldComet object which defines how the chunk generator should decorate the world. Decorations include (but are not limited to) ores, trees, lakes, structures, and custom caves (vanilla, however, does its caves at a different stage of generation).

The World Decorator is created via a builder. The method `addDecorator` is called each time you wish to add a WorldComet decorator. Vanilla's features can be turned into WorldComet decorators though the various factory methods in `FeatureDecorator`. Additionally, the feature decorator of a stronghold is already provided by WorldComet under `FeatureDecorator.STRONGHOLD`.

Decorators will run in the order you add them to the world decorator.

**Note: World Comet decorators should not be confused with the "Decorators" of vanilla minecraft!**

When adding vanilla features to WorldComet chunk generators, you will encounter what vanilla calls "decorators".
These vanilla decorators control the placement of vanilla minecraft's features in the world, and are an entirely separate thing from world comet's decorators. Do not confuse the two!

If you add a vanilla structure as a `FeatureDecorator`, you also need to enable that structure via the `enableStructure` method in the world decorator builder.

For our example chunk generator, we will use a world decorator with strongholds and vanilla oak trees.

```java
WorldDecorator worldDecorator = WorldDecorator.builder()
    .addDecorator(FeatureDecorator.STRONGHOLD)
    .enableStructure(StructureFeature.STRONGHOLD, StructureGenSettings.vanillaSettings())
    .addDecorator(FeatureDecorator.of(
        Feature.NORMAL_TREE.configure(DefaultBiomeFeatures.OAK_TREE_CONFIG),
        Decorator.COUNT_EXTRA_HEIGHTMAP.configure(new CountExtraChanceDecoratorConfig(2, 0.1f, 1)) // one of vanilla's "decorators."
    )
    .build();
```

## Part 4: Putting it All Together