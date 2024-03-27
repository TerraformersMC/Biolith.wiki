## API options

Biome placement can be configured in code by calling the static methods of `com.terraformersmc.biolith.api.biome.BiomePlacement` during the mod initialization phase.  It can also be configured via datapack JSON in `data/{name}/biolith/biome_placement.json`.

## API methods

* Biomes can be [added](./Multi-Noise_Placement) to multi-noise placement at specified noise hypercubes.
* Biomes can be [completely removed](./Multi-Noise_Placement) from multi-noise placement.

* Multi-noise biomes can be [replaced](./Biome_Replacement) at a specified proportion of their vanilla range.

* [Sub-biomes](./Sub-Biome_Placement) can replace multi-noise or replacement biomes based on a variety of matchers.
