## Adding Surface Rules

Each surface rule to be added requires the **dimension key** of the target dimension, an **identifier** to specify the rules owner, and one or more **surface rules**.

The namespace of the rules owner **must** match the namespace of the biome(s) to which the rule will apply in order to be compatible with TerraBlender.  Otherwise, when TerraBlender is present, the surface rules may not be applied.  Overriding the surface rules of vanilla biomes is also not allowed by TerraBlender.

If more than one surface rule with the same owner identifier is supplied, rules with identical owner id will be sequenced together by Biolith prior to injection.

### in code

* Methods: `addOverworldSurfaceRules`, `addNetherSurfaceRules`, `addEndSurfaceRules`
* ( :warning: v3.8+; see [here](./Upgrading-v3.7-to-v3.8) for the pre-3.8 versions )

```java
@Override
public void onInitialize() {
    SurfaceGeneration.addOverworldSurfaceRules(
        Identifier.of("minecraft", "rules/overworld"),
        MyMod::bootstrapRules);
}

public static MaterialRule bootstrapRules(RegistryAccess registryAccess) {
    HolderGetter<Biome> biomeGetter = registryAccess.lookupOrThrow(Registries.BIOME);
    HolderGetter<MaterialCondition> conditionGetter = registryAccess.lookupOrThrow(Registries.MATERIAL_CONDITION);

    MaterialCondition onFloor = MaterialRules.getCondition(conditionGetter, VanillaMaterialConditions.ON_FLOOR);

    SurfaceRules.RuleSource birchForest = condition(SurfaceRules.biome(biomeGetter, Biomes.BIRCH_FOREST),
            block(Blocks.CALCITE));

    SurfaceRules.RuleSource crimsonForest = condition(SurfaceRules.biome(biomeGetter, Biomes.CRIMSON_FOREST), sequence(
            condition(onFloor,
                    SurfaceRules.sequence(
                            SurfaceRules.condition(
                                    SurfaceRules.noiseCondition(NoiseParametersKeys.NETHER_WART, 1.17),
                                    block(Blocks.NETHER_WART_BLOCK)),
                            block(Blocks.CRIMSON_NYLIUM))),
            block(Blocks.NETHERRACK)));

    SurfaceRules.RuleSource warpedForest = condition(SurfaceRules.biome(biomeGetter, Biomes.WARPED_FOREST), sequence(
            condition(onFloor,
                    SurfaceRules.RuleSource.sequence(
                            SurfaceRules.condition(
                                    SurfaceRules.noiseCondition(NoiseParametersKeys.NETHER_WART, 1.17),
                                    block(Blocks.WARPED_WART_BLOCK)),
                            block(Blocks.WARPED_NYLIUM))),
            block(Blocks.NETHERRACK)));

    return condition(surface(), sequence(birchForest, crimsonForest, warpedForest)));
}
```

### as data

* Multiple surface rules can be specified in the `surface_rules` list.

Surface rules specified in JSON datapacks **must** parse correctly using Mojang's surface rule CODEC, or they may be silently discarded.  For more information about writing surface rules in JSON, see these sites:

* [Misode's Material Rule Generator](https://misode.github.io/worldgen/material-rule)
* [The Minecraft Wiki](https://minecraft.wiki/w/Surface_rule)
* [TheForsakenFurby's Surface Rule Guide](https://github.com/TheForsakenFurby/Surface-Rules-Guide-Minecraft-JE-1.18/blob/main/Guide.md)

```json
{
  "surface_rules": [
    {
      "dimension": "minecraft:overworld",
      "rules_owner": "biolith_examples:breaks_with_terrablender",
      "material_rules": [
        {
          "type": "minecraft:condition",
          "if_true": {
            "type": "minecraft:biome",
            "biome_is": [
              "minecraft:birch_forest"
            ]
          },
          "then_run": {
            "type": "minecraft:block",
            "result_state": "minecraft:calcite"
          }
        }
      ]
    },
    {
      "dimension": "minecraft:overworld",
      "rules_owner": "minecraft:rules/overworld",
      "material_rules": [
        {
          "type": "minecraft:condition",
          "if_true": {
            "type": "minecraft:above_preliminary_surface"
          },
          "then_run": {
            "type": "minecraft:sequence",
            "sequence": [
              {
                "type": "minecraft:condition",
                "if_true": {
                  "type": "minecraft:biome",
                  "biome_is": "minecraft:warped_forest"
                },
                "then_run": {
                  "type": "minecraft:condition",
                  "if_true": {
                    "type": "minecraft:not",
                    "invert": {
                      "type": "minecraft:noise_threshold",
                      "max_threshold": 1.7976931348623157e+308,
                      "min_threshold": 0.54,
                      "noise": "minecraft:netherrack"
                    }
                  },
                  "then_run": {
                    "type": "minecraft:condition",
                    "if_true": {
                      "type": "minecraft:y_above",
                      "add_stone_depth": false,
                      "anchor": {
                        "absolute": 31
                      },
                      "surface_depth_multiplier": 0
                    },
                    "then_run": {
                      "type": "minecraft:sequence",
                      "sequence": [
                        {
                          "type": "minecraft:condition",
                          "if_true": {
                            "type": "minecraft:noise_threshold",
                            "max_threshold": 1.7976931348623157e+308,
                            "min_threshold": 1.17,
                            "noise": "minecraft:nether_wart"
                          },
                          "then_run": {
                            "type": "minecraft:block",
                            "result_state": "minecraft:warped_wart_block"
                          }
                        },
                        {
                          "type": "minecraft:block",
                          "result_state": "minecraft:warped_nylium"
                        }
                      ]
                    }
                  }
                }
              },
              {
                "type": "minecraft:condition",
                "if_true": {
                  "type": "minecraft:biome",
                  "biome_is": "minecraft:crimson_forest"
                },
                "then_run": {
                  "type": "minecraft:condition",
                  "if_true": {
                    "type": "minecraft:not",
                    "invert": {
                      "type": "minecraft:noise_threshold",
                      "max_threshold": 1.7976931348623157e+308,
                      "min_threshold": 0.54,
                      "noise": "minecraft:netherrack"
                    }
                  },
                  "then_run": {
                    "type": "minecraft:condition",
                    "if_true": {
                      "type": "minecraft:y_above",
                      "add_stone_depth": false,
                      "anchor": {
                        "absolute": 31
                      },
                      "surface_depth_multiplier": 0
                    },
                    "then_run": {
                      "type": "minecraft:sequence",
                      "sequence": [
                        {
                          "type": "minecraft:condition",
                          "if_true": {
                            "type": "minecraft:noise_threshold",
                            "max_threshold": 1.7976931348623157e+308,
                            "min_threshold": 1.17,
                            "noise": "minecraft:nether_wart"
                          },
                          "then_run": {
                            "type": "minecraft:block",
                            "result_state": "minecraft:nether_wart_block"
                          }
                        },
                        {
                          "type": "minecraft:block",
                          "result_state": "minecraft:crimson_nylium"
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  ]
}
```
