# Configuration
This is the layout of each class file you make.
- Attribute Stats are vanilla attribute modifiers.
- Spell Names are what spells to run when activating the passive.
```YAML
!!com.github.rfsmassacre.heavenrpg.races.OriginClass
attributeStats:
- amount: 0.0
  attributeName: scale
  operationName: ADD
displayName: '&fExample Class'
name: ExamplePassiveSpell
spellNames:
  - ExampleSpell
```