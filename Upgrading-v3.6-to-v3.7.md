In Biolith 3.7, the code API has been modified in order to delay instantiation of surface rules until registries are available.  This was necessitated by Mojang's change to use biome holders for direct comparison in `SurfaceRules.isBiome()`.  Users of the surface rule code API will need to provide an implementation of the `RuleSourceBootstrapper` interface (functionally identical to a `Function<HolderGetter<Biome>, SurfaceRules.RuleSource>`) instead of an instantiated `SurfaceRules.RuleSource`.  This interface works similarly to dynamic registry datagen, where the necessary registry access is provided and can be used to create the RuleSource objects.

### in code

The simplest way to update to Biolith 3.7 is to:

- Modify your SurfaceRule provider to accept and use (as needed) the provided `HolderGetter<Biome>`.
- Modify your calls to `SurfaceGeneration.add(Overworld|Nether|End)SurfaceRules()` to provide the function.

For example, this 3.6 implementation:
```java
import static net.minecraft.world.level.levelgen.SurfaceRules.*;

// ...

@Override
public void onInitialize() {
    SurfaceGeneration.addOverworldSurfaceRules(
	Identifier.fromNamespaceAndPath(MyMod.MOD_ID, "surface_rules"),
	MyMod.createRules());

}

public static SurfaceRules.RuleSource createRules() {
    return ifTrue(isBiome(MyBiomes.DESERT_SHRUBLAND),
            ifTrue(noiseCondition(Noises.BADLANDS_SURFACE, 0.01D),
                    sequence(ifTrue(UNDER_FLOOR, block(Blocks.SAND)), block(Blocks.SANDSTONE))));
}
```

might become this 3.7 implementation:
```java
import static net.minecraft.world.level.levelgen.SurfaceRules.*;

// ...

@Override
public void onInitialize() {
    SurfaceGeneration.addOverworldSurfaceRules(
	Identifier.fromNamespaceAndPath(MyMod.MOD_ID, "surface_rules"),
	MyMod::bootstrapRules);

}

public static SurfaceRules.RuleSource bootstrapRules(HolderGetter<Biome> biomeGetter) {
    return ifTrue(isBiome(biomeGetter, MyBiomes.DESERT_SHRUBLAND),
            ifTrue(noiseCondition2d(Noises.BADLANDS_SURFACE, 0.01D),
                    sequence(ifTrue(UNDER_FLOOR, block(Blocks.SAND)), block(Blocks.SANDSTONE))));
}
```

If your rules do not use `SurfaceRules.isBiome()`, it is alternatively acceptable to construct the `RuleSourceBootstrapper` as follows:
```java
@Override
public void onInitialize() {
    SurfaceGeneration.addOverworldSurfaceRules(
	Identifier.fromNamespaceAndPath(MyMod.MOD_ID, "surface_rules"),
	(_) -> MyMod.createRules());

}
```

### as data

There are no changes to the data API.  (However, be aware there were changes in Mojang's SurfaceRule serialization.)

### See Also

The [Biolith example datapack](https://github.com/gniftygnome/biolith-examples/tags)
