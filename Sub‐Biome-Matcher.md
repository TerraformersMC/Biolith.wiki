## Using Sub-Biome Matchers

The purpose of sub-biome matchers is to specify the conditions under which a biome should be replaced by a sub-biome.  There are several different kinds of criteria, and several different targets for the criteria to match against.  A sub-biome matcher accepts a list of criteria to check, and if there are more than one criterion in the list, all must match in order for the matcher to match.

The primary distinction between criteria is the criterion type.  Depending on the type, different targets can be selected.

## Criterion Types

| ----- | ----- | ----- |
| *type* | *target* | *description* |
| ----- | ----- | ----- |
| biome | alternate | Evaluates whether replacement noise of specified target biome would select specified replacement biome. |
| biome | neighbor | Checks whether the specified biome is the closest by noise (after the selected biome). |
| biome | original | Checks whether the specified biome was the original biome before replacement. |
