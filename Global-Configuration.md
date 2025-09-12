## File

The global configuration is stored in the minecraft config directory as `biolith/general.json`.

:warning: Due to a bug, on Forge and Neoforge for 1.21 through 1.21.8, configuration may be stored in the `defaultconfigs` directory instead.

## Options

* enable_commands (boolean) - Whether to enable `/biolith` game commands.
* overworld_replacement_scale (integer in [1, 16]) - Adjusts the size of Overworld biome replacements.
* nether_replacement_scale (integer in [1, 16]) - Adjusts the size of Nether biome replacements.
* end_replacement_scale (integer in [1, 16]) - Adjusts the size of End biome replacements.

Scale options do not change the proportion of the biomes; they change the size of replaced and replacement biomes equally.  Users may wish to increase the scale if they are playing with Minecraft's large biomes option enabled, or if they have a lot of biome mods installed.

## Default Configuration

```
{
  "enable_commands": true,
  "overworld_replacement_scale": 4,
  "nether_replacement_scale": 2,
  "end_replacement_scale": 1
}
```
