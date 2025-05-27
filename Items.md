# Configuration
This is a single file. Add a new section on what you want the item to be.

Use `custom-model-data` to change what texture or model it should use that matches its `material`.
```YAML
ExampleWand:
  material: STICK
  amount: 1
  display-name: "&fExample Wand"
  lore:
    - "&7This wand is for casting spells!"
  custom-model-data: 0
ExampleItem:
  material: BOOK
  amount: 1
  display-name: "&fExample Item"
  lore:
    - "&7This item is to show you can make items."
  custom-model-data: 0
```