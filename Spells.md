# Abstract Spells
_These spells cannot be used directly. Use an implemented spell because this cannot be instantiated!_

## Base Spell
All spells include these options. You can add these to any spell config, which should take effect when loading the spells again.
```YAML
!!com.github.rfsmassacre.heavenrpg.spells.Spell
beneficial: false
bindable: true
cooldown: 0
customModelId: 0
dot: 0.2
range: 0.0
level: 0
targetSelf: false
internalName: BaseSpell
displayName: "&fBase Spell"
cooldownMessage: "&f{spell}&r &cis on cooldown! &4(&e{time}&4)"
levelMessage: "&f{spell}&r &crequires you to be &eLVL {level}&c!"
```

## Buff Spell
This is for spells that have a duration of how long they should last and whether you can turn them off early.
```YAML
!!com.github.rfsmassacre.heavenrpg.spells.BuffSpell
duration: 1
effectInterval: 20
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