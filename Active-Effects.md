An Active Effect (AE) is the native Foundry functionality for modifying the nature/attributes/abilities of an Item or Actor in some way: it functions as a container for one or more _changes_. In the Shadowdark system, AEs are normally wrapped in an Effect Item, but you can also attach them directly to Actors. When attached to an Item, the Item transfers an AE's changes to the parent Actor whenever the Item is equipped, identified, and not stashed.

## The AE Panel
The screenshot below shows the AE Panel in the Effects tab of the Player sheet. 

<img width="628" height="167" alt="active-effect-panel" src="https://github.com/user-attachments/assets/8f54984a-68a9-4132-8935-5286792a6a81" />

1. **Pre-defined Active Effects**. This dropdown lists common AEs associated with Class, Ancestry, and Talent rolls. Selecting one opens the AE UI with the Change Attribute Key pre-populated (see below).
2. **Add Active Effect icon.** Click this to open the AE UI to create a new AE.
3. **Source**. The origin of the AE. In this example, _Mighty_ is an Ancestry Talent. The Talent type is shown on the Talents tab of the Player sheet.
4. **Toggle Effect.** Click to enable/disable the AE.
5. **Toggle Situational.** Click to enable/disable the AE's situational status. Enabled makes the AE optionally applicable in the attack roll dialog.
6. **Edit Effect.** Click to open the AE UI.
7. **Delete Effect.** Click to delete.

## The AE UI

<img width="562" height="655" alt="ae-ui" src="https://github.com/user-attachments/assets/0ec1ff70-324d-4df4-8ce9-2b133986e337" />

## Attribute Keys
AE changes require attribute keys that are mapped to fields on the Player sheet. Below is a list of possible keys. Options are separated by the pipe `|` character. To find an entity's UUID, [see the FAQ](FAQ#what-is-a-uuid-where-do-i-find-it).

| Key | Value |
|----|--------|
| `system.abilities.str\|dex\|con\|int\|wis\|cha.value` | Number
| `system.ancestry` |UUID|
| `system.alignment` |lawful \| neutral \| chaotic
| `system.attributes.ac.value` | Number
| `system.attributes.ac.this\|armor_base_type\|name_of_property\|unarmored` | Number
| `system.attributes.hp.max` | Number 
| `system.attributes.hp.value` | Number
| `system.background` | UUID
| `system.class` | UUID
| `system.coins` | UUID
| `system.coins.gp\|sp\|cp int` | Number
| `system.deity` | UUID
| `system.languages` | UUID
| `system.level.value` | Number
| `system.level.xp` | Number
| `system.luck.available` | Number
| `system.luck.remaining` | Number
| `system.patron` | UUID
| `system.renown` | Number
| `system.slots` | Number
| `system.spellcastingClasses` | bard \| cleric \| seer \| warlock \| witch \| wizard

## Examples
### Know a language
- Key: system.languages
- Change Mode: ADD
- Value: Compendium.shadowdark.languages.Item.hW4BI5ySXhxQiYiV