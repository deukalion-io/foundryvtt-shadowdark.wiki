## Description
The identify feature allows GMs to designate items of certain types as "unidentified".

When the GM **checks** the item's `Unidentified` checkbox:
- item effects are disabled
- certain Item Sheet UI elements are hidden from the Player (see below)
- spells from Scrolls and Wands are not output to the **Spells from Items** section on the Spells tab of the Player Sheet
- item effects are not output to the **Active Effects** section on the Effects tab of the Player Sheet.

When the GM **unchecks** the item's `Unidentified` checkbox:
- item effects are enabled
- certain UI elements become visible to the Player
- the item's name is replaced with the `Identified Name`
- the item's `Description` is replaced with the `Identified Description`.

If an unidentified Potion is used by the Player, the `Identified Description` is appended to the item Description prior to outputting the Chat card.

## Identifiable Item Types
- Armor
- Basic
- Potion
- Scroll
- Wand
- Weapon

## Item UI Element Visibility

### Armor, Basic, and Weapon

UI Element | GM | Player
-- | -- | --
Effects Tab | Visible if Magic Item checked | Hidden until Identified, then visible if Magic Item checked
GM Only panel | Always visible | Always hidden
Identify Tab | Visible if Unidentified checked | Always hidden
Magic Item checkbox | Always visible | Hidden until Identified
Unidentified checkbox | Always visible | Always hidden

### Potion
As in first table with the following overrides.
UI Element | GM | Player
-- | -- | --
Effects Tab | Always visible | Hidden until Identified
Magic Item checkbox | Not present | Not present

### Scroll and Wand
As in first table with the following overrides and additions.
UI Element | GM | Player
-- | -- | --
Caster Classes panel | Always visible | Hidden until Identified
Effects Tab | Not present | Not present
Magic Item checkbox | Not present | Not present
Spell panel | Always visible | Hidden until Identified

