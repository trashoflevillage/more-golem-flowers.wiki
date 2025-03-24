# Registering a Golem Type
To add a Golem Type, I recommend creating a new class called something to the effect of `ModGolemTypes.`

You'll want to create a field for each golem type you add and call the `GolemType.register()` method.

The register method takes two parameters: An Identifier for your golem type and a `GolemType`.

To create a golem type, you need to construct it. The constructor takes two parameters: A factory for a flower type and a biome tag for the golem to spawn in.

The flower type provided in the constructor does **not** change the drops. Those are manually defined by modifying the iron golem's vanilla loot table. I may come back to change this in the future.

An example of how Biome Golems registers one of its golem types can be seen below.

```java
public static final GolemType ALLIUM = register(
    Identifier.of("biome_golems", "allium"),
    new GolemType((n) -> Blocks.ALLIUM, ModTags.Biomes.SPAWNS_ALLIUM_GOLEM)
);
```

# Custom Textures
By default, your golem's texture will be at `<YOUR_MOD_ID>/textures/entity/iron_golem/<YOUR_TYPE_NAME>.png`.

However, if you want a texture that changes, similar to the Eyeblossom Golem's, you'll need to call the `IronGolemTextureRegistry.register()` method. **This should be called on the client side.**

This method takes two parameters: The identifier for your golem's type, and a GolemTextureFactory, which would be a lambda that outputs a texture identifier, and takes a GolemType and an IronGolemRenderState as input.

Below is how the Eyeblossom golem's texture is registered:
```java
        register(Identifier.of("biome_golems", "eyeblossom"), (type, renderState) -> {
            if (((IronGolemRenderStateMixinAccess)renderState).isNight()) {
                return Identifier.of(BiomeGolems.MOD_ID, "textures/entity/iron_golem/open_eyeblossom.png"); // Notice how this contains the full path to the texture as well as the file extension.
            }
            return Identifier.of(BiomeGolems.MOD_ID, "textures/entity/iron_golem/closed_eyeblossom.png");
        });
```