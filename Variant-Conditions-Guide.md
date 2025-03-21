For basic information on F&A's texture variants, I recommend reviewing [their guide](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/Texture-Variants) first.

Prehistoric Variants adds two new variant conditions, as well as a handful of new skins to showcase them.  The following guide explains how to use these new variant types.

# Shared fields
Before delving into the individual types, let's take a look at some fields that occur in both of them.  These fields can be applied to conditions of either the random or spawn biome type.

## Inheritance Chance
Inheritance chance is the chance that this variant will be passed down to the offspring from one of the parents (randomly selected with 50/50 chance) during breeding.  It ranges from 0 (never inherited) to 1 (always inherited), and defaults to 0 if this field is omitted.
```
"inheritance_chance": 0.1 // 10% chance of inheritance
```
## Required Mods
Required mods checks a list of modids to see if any are installed.  The `require_all` condition determines whether or not _all_ listed mods must be installed, or just _one_ of the listed mods is required (default behavior if this field is absent).  If the `required_mods` section is not included, the skin will spawn regardless of what mods are installed.

This is helpful if you're hoping to create a pack with easter eggs when a specific other mod is included!
```
"required_mods": {
  // A list of modids to check for
  "mods": [
    "modid1",
    "modid2"
  ],
  "require_all": true // Because require all is true, both modid1 and modid2 must be installed for this skin to be selected
}
```
# Random
Skins with the random type have a chance to randomly occur at any time, whether from breeding or newly spawned creatures from eggs/mammals or natural spawns (i.e. via Prehistoric Spawns).  It only uses the `spawn_chance`, `inheritance_chance`, and `required_mods` fields.  The melanistic smilodon skin is a random spawn, and its conditions are as follows:
```
"textureName": "melanistic",
"conditions": [
  {
    "type": "random",
    "spawn_chance": 0.01, // This skin has a 1% chance of occurring on initial spawn
    "inheritance_chance": 0.1 // This skin has a 10% chance of being inherited
  }
]
```
# Spawn Biome
Skins with the spawn biome type have a chance to occur when an entity first spawns into the world.  Note that they do _not_ occur when a baby is born from two prehistoric parents (but _will_ still occur when a mammal is born via DNA).  It uses the `spawn_chance`, `inheritance_chance`, and `required_mods` fields, as well as the unique field `biome_tag`, which takes the name of a tag to test the biome at time of spawn against.  The snowy smilodon skin is a random spawn, and its conditions are as follows:
```
"textureName": "snowy",
"conditions": [
  {
    "type": "spawn_biome",
    "biome_tag": "prehistoricvariants:snowy_smilodon_biomes", // If the current biome matches the snowy_smilodon_biomes tag, this skin may spawn
    "spawn_chance": 1, // This skin has a 100% chance of occurring on spawn in an appropriate biome
    "inheritance_chance": 1 // This skin has a 100% chance of being inherited (so normal smilodon x snowy smilodon = 50% normal, 50% snowy)
  }
]
```