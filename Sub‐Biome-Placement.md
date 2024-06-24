:information_source: This documentation is for Biolith version 3.  For Biolith version 2, [go here](./Sub‐Biome-Placement-v2).<br />
:information_source: For information on upgrading from Biolith 2 to Biolith 3, [go here](./Upgrading-v2-to-v3).

## Add Sub-Biomes

Adding a sub-biome requires the relevant **dimension key**, the **biome key** of the target biome to replace, the **biome key** of the biome to replace it with, and a [criterion](./Criterion) indicating the conditions for replacement of the target biome.  Sub-biomes can target [replacement biomes](./Biome-Replacement) as well as vanilla/data biomes.

## in code

* Methods:  `addSubOverworld`, `addSubNether`, `addSubEnd`
* See also: [criterion](./Criterion)

```java
// Adding Old Growth Pine Taiga as a sub-biome in the noise-based center of the Desert biome.
BiomePlacement.addSubOverworld(
        BiomeKeys.DESERT,
        BiomeKeys.OLD_GROWTH_PINE_TAIGA,
        CriterionBuilder.ratioMax(
                RatioTargets.CENTER,
                0.2f));

// Adding our End midlands biome adjacent to its matching highlands biome.
BiomePlacement.addSubEnd(
        BiomeKeys.END_MIDLANDS,
        midlands,
        CriterionBuilder.alternate(
                highlands,
                BiomeKeys.END_HIGHLANDS));

// Adding a forest clearing sub-biome to a forest, based on PV noise.
BiomePlacement.addSubOverworld(
        myforest,
        myclearing,
        CriterionBuilder.deviationMin(
                BiomeParameterTargets.PEAKS_VALLEYS,
                0.05d));
```

## as data

* Multiple sub-biomes can be specified in the `sub_biomes` list.
* See also: [criterion](./Criterion)
<br />

* Adding Old Growth Pine Taiga as a sub-biome in the noise-based center of the Desert biome.
```json
{
  "sub_biomes": [
    {
      "dimension": "minecraft:overworld",
      "target": "minecraft:desert",
      "biome": "minecraft:old_growth_pine_taiga",
      "criterion": {
        "type": "biolith:ratio",
        "target": "center",
        "max": 0.2
      }
    }
  ]
}
```

* Adding our End midlands biome adjacent to its matching highlands biome.
```json
{
  "sub_biomes": [
    {
      "dimension": "minecraft:the_end",
      "target": "minecraft:end_midlands",
      "biome": "mymod:my_midlands",
      "criterion": {
        "type": "biolith:alternate",
        "biome": "mymod:my_highlands",
        "alternate": "minecraft:end_highlands"
      }
    }
  ]
}
```

* Adding a forest clearing sub-biome to a forest, based on PV noise.
```json
{
  "sub_biomes": [
    {
      "dimension": "minecraft:overworld",
      "target": "mymod:forest",
      "biome": "mymod:forest_clearing",
      "criterion": {
        "type": "biolith:deviation",
        "target": "peaks_valleys",
        "min": 0.05
      }
    }
  ]
}
```
