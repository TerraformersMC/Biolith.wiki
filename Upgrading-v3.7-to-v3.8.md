In Biolith 3.8, the API has adapted to Mojang's renames of the material (ne surface) rule and related classes and methods.  Additionally, it is now necessary to have access to the material condition registry when finalizing material rules, so Biolith has switched from providing access to the biome registry to providing full registry access.

:warning: First of all, these changes build on the changes introduced in Biolth 3.7, so if you are upgrading from Biolith 3.6 or earlier, see the [Upgrading v3.6 to v3.7](./Upgrading-v3.6-to-v3.7) page as well.

### in code

* The `SurfaceRuleBootstrapper` API class has been renamed to `MaterialRuleBootstrapper`.
* The `MaterialRuleBootstrapper` API now provides a `RegistryAccess` instance instead of `HolderGetter<Biome>`.
* Note the vanilla changes, such as `SurfaceRule.RuleSource` becoming `MaterialRule`.

This implementation for Biolith 3.7:

```java
import static net.minecraft.world.level.levelgen.material.MaterialRules.*;

// ...

public static SurfaceRules.RuleSource bootstrapRules(HolderGetter<Biome> biomeGetter) {
    return ifTrue(isBiome(biomeGetter, MyBiomes.DESERT_SHRUBLAND),
            ifTrue(noiseCondition2d(Noises.BADLANDS_SURFACE, 0.01D),
                    sequence(ifTrue(UNDER_FLOOR, block(Blocks.SAND)), block(Blocks.SANDSTONE))));
}
```

might become this Biolith 3.8 implementation:

```java
import static net.minecraft.world.level.levelgen.material.MaterialRules.*;

// ...

public static MaterialRule bootstrapRules(RegistryAccess registryAccess) {
    HolderGetter<Biome> biomes = registryAccess.lookupOrThrow(Registries.BIOME);
    HolderGetter<MaterialCondition> conditions = registryAccess.lookupOrThrow(Registries.MATERIAL_CONDITION);

    MaterialCondition underFloor = MaterialRules.getCondition(conditions, VanillaMaterialConditions.UNDER_FLOOR);

    return ifTrue(isBiome(biomes, MyBiomes.DESERT_SHRUBLAND),
            ifTrue(noiseCondition2d(Noises.BADLANDS_SURFACE, 0.01D),
                    sequence(ifTrue(underFloor, block(Blocks.SAND)), block(Blocks.SANDSTONE))));
}
```

### as data

There are no changes to the data API.

### See Also

The [Biolith example datapack](https://github.com/gniftygnome/biolith-examples/tags)
