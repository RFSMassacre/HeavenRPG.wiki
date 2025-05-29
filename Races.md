# Configuration
This is the layout of each race file you make.
- Attribute Stats are vanilla attribute modifiers.
- Spell Names are what spells to run when activating the passive.
```YAML
!!com.github.rfsmassacre.heavenrpg.races.OriginRace
# This lets you customize the entity attributes to a race.
attributeStats:
  # Amount (Double)
- amount: 0.0
  # Attribute (String) 
  attributeName: scale
  # Attribute Modifier Operation
  operationName: ADD
#This lets you change the damage modifier of a race when receiving damage of a certain type.
damageModifiers:
  player_attack: 0.5
  mob_attack: 0.5
# The display name of the race. (String)
displayName: '&fExample Race'
# The internal name of the race.
name: ExampleRace
# List of spells that this race can use.
spellNames:
  - ExampleSpell
```