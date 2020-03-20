WorldComet is designed to allow freedom of world generation while also being abstracted from the underlying world generation mechanisms, and so can seem overwhelming to those not already familiar with the api. This tutorial series will guide you through the use of WorldComet for creating a chunk generator and world type for minecraft.

The tutorial series starts with a basic chunk generator and world type, then goes more in depth into each aspect of the world generator.

Prerequisites:
* An understanding of the java programming language
* A Fabric modding workspace with WorldComet added as a library


**[Next Tutorial ->](https://github.com/valoeghese/WorldComet/wiki/Basic-World-Type)**

## Adding WorldComet as a library

Firstly, make sure you have a fabric mod development environment set up for the current targeted minecraft version or higher (`20w12a`)

WorldComet is available on the fabric maven (Modmuss50's maven), so as long as your fabric workspace setup works, you only need to add two lines to include it in your mod.
The first line adds it to your workspace, and the second line includes it as a jar inside your mod.

Put this in the `dependencies` section of your `build.gradle`:

```groovy
modImplementation "tk.valoeghese:WorldComet:1.1.0"
include "tk.valoeghese:WorldComet:1.1.0"
```

To update to a newer version, just change `1.1.0` to whatever the latest version of WorldComet is!