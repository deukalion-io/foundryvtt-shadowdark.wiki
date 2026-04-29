An Active Effect (AE) is the native Foundry functionality for modifying the nature/attributes/abilities of an Item or Actor in some way: it functions as a container for one or more _changes_. In the Shadowdark system, AEs are normally wrapped in an Effect Item, but you can also attach them directly to Actors. When attached to an Item, the Item transfers an AE's changes to the parent Actor whenever the Item is equipped, identified, and not stashed.

## The AE Panel

The screenshot below shows the AE Panel in the Effects tab of the Player sheet. 

<img width="628" height="167" alt="active-effect-panel" src="https://github.com/user-attachments/assets/8f54984a-68a9-4132-8935-5286792a6a81" />

1. **Pre-defined Active Effects**. This dropdown lists common AEs associated with Class, Ancestry, and Talent rolls. Selecting one opens the AE UI with the Change Attribute Key pre-populated (see below).
2. **Add Active Effect icon.** Click this to open the AE UI to create a new AE.
3. **Source**. The origin of the AE. In this example, _Mighty_ is an Ancestry Talent. The Talent type is shown on the Talents tab of the Player sheet.
4. **Toggle Effect.** Click to enable/disable the AE. This button corresponds with _Effect Suspended_ in AE UI.
5. **Toggle Situational.** Click to enable/disable the AE's situational status. Enabled makes the AE optionally applicable in the attack roll dialog.
6. **Edit Effect.** Click to open the AE UI.
7. **Delete Effect.** Click to delete.

## The AE UI

The screenshot below shows the AE UI. Note that the Duration tab fields are not used (yet) in the Shadowdark system: duration is managed by the wrapping Effect Item.

### Details Tab

<img width="562" height="655" alt="ae-ui" src="https://github.com/user-attachments/assets/0ec1ff70-324d-4df4-8ce9-2b133986e337" />

1. **Icon.** Click to change.
2. **Icon Tint Color.** Applies selected color to Status Condition icon (if selected).
3. **Effect Description.** On Talents tab of Player sheet, displays on  when Talent name is clicked and in chat when Talent icon is clicked.
4. **Effect Suspended.** Check to disable effect. This checkbox corresponds with _Toggle Effect_ in AE Panel.
5. **Apply Effect to Actor.** Applies the AE changes to the Actor possessing the AE. Should always be checked.
6. **Status Conditions.** Applies the selected Status Conditions to the Actor and icons to the token.

### Changes Tab

<img width="558" height="305" alt="changes-tab" src="https://github.com/user-attachments/assets/64781ff6-bd31-40c9-8f98-86dd10c55cc7" />

1. **Attribute Key.** Tells the system where to look for the change. See Attribute Keys tables below.
2. **Change Mode.** How the change will be applied. Usually this will be _Add_. A thief's _Backstab_ might use _Multiply_, and a cursed item might _Override_ an stat score.
3. **Value.** The text, UUID, or number value that the change will apply.
4. **Priority.** Priority determines the order changes are applied in. The higher the number, the later it applies. A Change Mode of _Override_ would be placed 
5. **Add Change icon.** Click to add another change.

## Attribute Keys

AE changes require attribute keys that are mapped to fields on the Player sheet. Below is a list of possible keys. Options are separated by the pipe `|` character. 

> [!IMPORTANT]
> - Formulas can be used but they must resolve to a number, e.g., `1 + floor(@level.value / 2)`.
> - [How to find an entity's UUID](FAQ#what-is-a-uuid-where-do-i-find-it) 
> - [How to slugify a spell name](FAQ#whats-a-slugified-name) 

### Character Keys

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

### Roll Keys
| Type | Key | Value |
|------|-----|-------|
| Spell | `system.roll.spell.advantage.all\|slugified-name-of-spell` | advantage: 1<br>disadvantage: -1

system.roll.spell.bonus.<all|name_of_spell> string

system.roll.spell.damage.<all|name_of_spell> string

Attacks
system.roll.<attack|melee|ranged>.advantage.<all|this|weapon_type|name_of_property> int < 1 or -1 >

system.roll.<attack|melee|ranged>.bonus.<all|this|weapon_type|name_of_property> string

system.roll.<attack|melee|ranged>.damage.<all|this|weapon_type|name_of_property> string

system.roll.<attack|melee|ranged>.extra-damage-die.<all|this|weapon_type|name_of_property> int

system.roll.<attack|melee|ranged>.upgrade-damage-die.<all|this|weapon_type|name_of_property> int < 4 to -4 >

system.roll.<attack|melee|ranged>.critical-multiplier.<all|this|weapon_type|name_of_property> int

system.roll.<attack|melee|ranged>.critical-threshold.<all|this|weapon_type|name_of_property> int

system.roll.<attack|melee|ranged>.failure-threshold.<all|this|weapon_type|name_of_property> int

Class Abilities
system.roll.ability.advantage.<all|name_of_ability> int < 1 or -1 >

system.roll.ability.bonus.<all|name_of_ability> string

system.roll.ability.damage.<all|name_of_ability> string

Class Talents
system.bonus.backstabdice int

HP
system.roll.hp.advantage int < 1 or -1 >

system.roll.hp.bonus string

Initiative
system.roll.initiative.advantage int < 1 or -1 >

system.roll.initiative.bonus string

Stats
system.roll.stat.advantage.<all|str|dex|con|int|wis|cha> int < 1 or -1 >

system.roll.stat.bonus.<all|str|dex|con|int|wis|cha> int



## Examples
### Know a language
- Attribute Key: system.languages
- Change Mode: ADD
- Value: Compendium.shadowdark.languages.Item.hW4BI5ySXhxQiYiV