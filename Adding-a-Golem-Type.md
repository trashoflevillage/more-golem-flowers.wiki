To add a Golem Type, I recommend creating a new class called something to the effect of `ModGolemTypes.`

You'll want to create a field for each golem type you add and call the `GolemType.register()` method.

The register method takes two parameters: An Identifier for your golem type and a `GolemType`.

To create a golem type, you need to construct it. The constructor takes two parameters: A factory for a flower type and a biome tag for the golem to spawn in.

An example of how Biome Golems registers one of its golem types can be seen below.

```java
    public static final GolemType ALLIUM = register(
        Identifier.of("biome_golems", "allium"),
        new GolemType((n) -> Blocks.ALLIUM, ModTags.Biomes.SPAWNS_ALLIUM_GOLEM)
    );
```