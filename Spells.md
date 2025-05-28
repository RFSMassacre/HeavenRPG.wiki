# Abstract Spells
_These spells cannot be used directly. Use an implemented spell because this cannot be instantiated!_

## Base Spell
All spells include these options. You can add these to any spell config, which should take effect when loading the spells again.
```YAML
!!com.github.rfsmassacre.heavenrpg.spells.Spell
# Whether the spell can target allies if true or target enemies if false. (Booelan)
beneficial: false
# Whether you can keybind this spell. (Boolena)
bindable: true
# Determines how many milliseconds until you can use this spell again. (Long)
cooldown: 0 
# Radius from the center point of the cursor to count as targetting an entity or block. (Double)
dot: 0.2 
# Determines how far this spell can target. (Double)
range: 0.0
# Minimum required level. (Integer)
level: 0
# Whether it should target the caster. If true, it disables range checks. (Boolean)
targetSelf: false
# Internal name of spell. (String)
internalName: BaseSpell
# Formatted name of spell. (String)
displayName: "&fBase Spell"
# Action message for when spell is on cooldown. (String)
cooldownMessage: "&f{spell}&r &cis on cooldown! &4(&e{time}&4)"
# Action message for when the caster is underleveled for this spell. (String)
levelMessage: "&f{spell}&r &crequires you to be &eLVL {level}&c!"
```

## Buff Spell
This is for spells that have a duration of how long they should last and whether you can turn them off early.
```YAML
!!com.github.rfsmassacre.heavenrpg.spells.BuffSpell
# Determines how long this buff lasts in milliseconds. (Long)
duration: 1
# Determines how often the effect plays. (Long)
effectInterval: 20
# Determines if you can toggle this buff off early. (Boolean)
toggle: false
```

# Implemented Spells
When using these spells, use the tag provided below on the first line.

## Passive Spell
This spell is used to run other spells on a timer. Whatever type of filtering you need is done within the inner spells themselves that are written into the file. If they cannot cast an inner spell, then it fails to continue down the list.
```YAML
!!com.github.rfsmassacre.heavenrpg.spells.PassiveSpell
interval: 20
spellNames:
  - "ExampleSpell"
```

## Potion Spell
This spell gives a specific potion effect with a random amplification and duration between the minimum and maximum. You can set this to be the same number if you want a specific number rather than a random one.

When setting a value to `potionTypeName` of a potion effect that exists in Minecraft, it will use that. If not, it uses whatever value is given in `potionCategoryName`. If that isn't set either, then it will not filter any potion effects when randomly selecting one.

```YAML
!!com.github.rfsmassacre.heavenrpg.spells.PotionSpell
amplifyMax: 1
amplifyMin: 0
durationMax: 6000
durationMin: 3000
potionTypeName: null
potionCategoryName: BENEFICIAL
potionReceived: "&f{sender}&e has given you &b{potion} {amplify}&e!"
potionSent: "&7You gave &f{target}&7 &b{potion} {amplify}&7!"
```