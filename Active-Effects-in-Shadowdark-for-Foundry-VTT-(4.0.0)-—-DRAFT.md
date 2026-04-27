This guide 

## 1. What Are Active Effects?

Active Effects are Foundry's general-purpose mechanism for changing data on a sheet — bumping AC by 1, granting advantage on a save, doubling damage with a particular weapon, applying a status condition, and so on.

In Shadowdark 4.0.0, Active Effects power:

- **Conditions** (Charmed, Afraid, Asleep, Blind, Drained, Paralyzed, etc.)
- **Talent benefits** (Stone Skin's level-scaling AC bonus, Dual Wield's +1 AC, weapon-mastery dice, advantages on rolls)
- **Magic item bonuses** (+1 weapons, Cloaks of Protection, rings, boots, etc.)
- **Spell, scroll and wand effects** (temporary buffs and debuffs, spell-cast advantages)
- **Light sources** (torches, lanterns, light spells — the system uses an Active Effect to register the light template)
- **Encumbrance / inventory adjustments** (extra gear slots from a Bag of Holding, Mule talent, etc.)

Internally these are all the same concept: an Active Effect attached to an Item, which transfers its changes to the parent Actor whenever the Item is present, equipped, identified and not stashed.

## 2. How Shadowdark Interfaces With Foundry

The system is built on Foundry's **modern (non-legacy) effect transfer model**. Practically, that means:

- Effects "live" on the Item that defines them. When that Item is on an Actor, the Actor automatically inherits the effect — there's no separate copy of the effect on the Actor.
- Removing or unequipping the Item removes the effect's contribution; you don't have to manually clean anything up on the Actor sheet.
- The system uses Foundry's stock Active Effect configuration sheet for editing individual effects. Everything Shadowdark-specific is layered on top through:
  - A **Predefined Effects dropdown** on the Effects tab (so you don't need to type Foundry attribute paths by hand).
  - A custom **Effect Panel** in the canvas sidebar that surfaces conditions, temporary effects and (optionally) passive effects on the controlled actor.
  - A **suppression rule** that automatically silences effects when their parent Item is stashed, unequipped, or unidentified.

The system registers a **custom ActiveEffect class** and an **Effect item type**, and listens to a handful of Foundry hooks to keep durations, the Effect Panel and combat cleanup working correctly. From a user's point of view, the only thing you usually need to know is: *put the effect on the right Item, and the system will take care of the rest.*

## 3. The Anatomy of an Effect

Every Active Effect in Shadowdark has three parts:

1. **A parent Item.** Effects are not standalone — they're attached to a Talent, a piece of Armor, a Weapon, a Spell, a Scroll, a Wand, a Basic gear item, an Effect item, or a Condition. The parent's state (equipped, stashed, identified) controls whether the effect is active.
2. **One or more "Changes."** Each change targets a specific attribute on the actor (for example "AC", "Strength", "Melee Attack Bonus"), with a mode (Add, Multiply, Override, Upgrade, Downgrade) and a value. The Predefined Effects dropdown fills these in for you.
3. **Optional metadata:**
   - **Duration** (rounds, turns, seconds, minutes, hours, days, focus, permanent, unlimited, instant) — used for tracking expiration.
   - **Situational flag** — marks the effect as "only when relevant" (you'll choose whether to apply it at roll time).
   - **Transfer flag** — whether the effect propagates from the Item to the Actor (this is normally on; only turn it off for inert/decorative effects).

### Effect Categories

The Shadowdark Effect item recognises three categories:

| Category | Used for | Where it shows on the Actor |
|---|---|---|
| **Condition** | Charmed, Afraid, Drained… (status conditions) | Effect Panel, conditions strip |
| **Effect** | Buffs/debuffs from spells, scrolls, potions, situational items | Effect Panel, temporary effects |
| **Light** | Torches, lanterns, light spells | Effect Panel + scene lighting |

Bonuses delivered by Talents, Armor, Weapons, Spells, etc. are not "Effect items" — they are *active effects embedded on those items directly*, and they show up in the passive effects section of the Effect Panel (when that setting is enabled).

## 4. Adding an Active Effect to an Item

You add Active Effects from the **Effects tab** of any Item sheet (Talent, Armor, Weapon, Spell, Scroll, Wand, Basic gear, Effect item, etc.).

The Effects tab has two pieces:

1. **Predefined Effects dropdown** — the easy path. Pick a recipe, the system creates and configures the effect for you.
2. **Active Effects list** — the manual path. Standard Foundry create / edit / delete / toggle controls plus a Shadowdark "toggle situational" control.

### Method A — Using a Predefined Effect (recommended)

1. Open the Item sheet and go to the **Effects** tab.
2. From the **"Add Predefined Effect"** dropdown, choose the effect you want (see the catalogue in §6).
3. If the effect needs more information (e.g. *which* armor type, *which* spell, *which* light template), the system will pop up a selection dialog. Pick the right value and confirm.
4. The effect appears in the list and can be edited like any other.

This is almost always what you want, because it sets the underlying attribute path correctly without you having to know it.

### Method B — Adding a Custom Effect Manually

1. On the **Effects** tab, click the **+ Create** button.
2. Foundry opens the standard Active Effect configuration sheet.
3. On the **Effects** sub-tab, click **Add Effect** and fill in:
   - **Attribute Key** — the data path on the actor to modify.
   - **Change Mode** — Add, Multiply, Override, Upgrade, Downgrade.
   - **Effect Value** — a number or deterministic formula. Note: roll formulas like `1d6` are *not* allowed in numeric fields; the value must resolve deterministically.
4. Save the sheet. The change applies as soon as the Item is on an Actor and not suppressed.

You'll only need Method B for things outside the predefined catalogue — most users never need it.

## 5. How Effects Reach the Actor

Once an effect is on an Item:

- **Equipping / adding the Item to an Actor** is what activates it. Just drag the Item onto a character — the effect transfers automatically.
- **Equipped state matters.** Armor that isn't equipped doesn't apply its AC bonus. Weapons that aren't held don't apply weapon-specific bonuses. The system automatically suppresses effects on unequipped items where equipping is meaningful.
- **Stashed items** (moved to the stash on the inventory tab) suppress all of their effects until you take them out again.
- **Unidentified magic items** suppress their effects too, so a player who hasn't yet identified a magic sword won't get its bonus.
- **Conditions** are usually applied either by dropping a condition Effect from the **Conditions** compendium onto the actor, or via the token HUD's status effect tray.

You don't have to "turn an effect on" on the Actor sheet — the act of being on the actor (and not suppressed) *is* what activates it.

### Situational Effects

Some bonuses only apply in certain circumstances (e.g. "+1 to attack against giants"). Mark these effects as **situational** using the situational toggle on the effect's row in the Effects tab.

When an effect is situational:

- It doesn't apply automatically on every roll.
- When you make a roll the effect could apply to, the system gives you a chance to opt the effect in for that specific roll.

This avoids the trap of forgetting that a +1 was buried in a passive bonus on every attack.

## 6. The Predefined Effect Catalogue

The dropdown exposes 39 effect recipes covering essentially everything in the rulebook. The most commonly used ones are listed below (grouped). When a recipe needs a parameter (a weapon, an armor type, a spell, a light template) the system will prompt you for it via a dialog when you add the effect.

**Ability Scores**
- Ability Improvement (Str, Dex, Con, Int, Wis, Cha) — adds 1 to the chosen score.
- Permanent Ability Override (Str, Dex, Con, Int, Wis, Cha) — sets the chosen score to 18 (used by talents like *Mighty Strike*, magic items like *Tome of Strength*, etc.).

**Armor Class**
- AC Bonus — flat +1 (or other value) to AC.
- AC Bonus from Attribute — links AC to an ability mod (used by mage armor, etc.).
- Armor Mastery — +1 AC when wearing a specific armor type (you pick the type).
- Stone Skin Talent — special level-scaling formula `2 + floor(level/2)`.
- Unarmored AC Bonus — only applies while unarmored.

**Attacks & Damage**
- Melee Attack Bonus / Melee Damage Bonus — global +X to all melee.
- Ranged Attack Bonus / Ranged Damage Bonus — global +X to all ranged.
- Weapon Attack Bonus / Weapon Damage Bonus — bonus for *this specific weapon*. (Use these on +1 swords, magic bows, etc.)
- Weapon Damage Multiplier — overrides the multiplier (e.g. 2x).
- Damage Multiplier — global multiplier across all attacks.
- Critical Failure / Critical Success Threshold — change which numbers count as crit fail/success.
- Crit Multiplier — change the crit damage multiplier.
- Weapon Damage Die D12 — upgrade the chosen weapon's die to a d12.
- Weapon Damage Die Improvement By Property — incremental die upgrades (used by mastery, talents, etc.).
- Weapon Mastery — adds the weapon-mastery bonus.

**Spellcasting**
- Spellcasting Bonus — advantage / bonus on all spell casting rolls.
- Spell Advantage (specific spell) — advantage on a chosen spell only.
- Spell Damage Bonus — flat damage bonus to spells.
- Spellcasting Classes — adds a spellcasting class to a character (used by certain talents/items).

**Other**
- HP Advantage — advantage on HP rolls.
- Initiative Advantage — advantage on initiative.
- Additional Gear Slots — increases inventory capacity.
- Light Source — registers a chosen light template (torch, lantern, light spell, etc.) and ties it to the effect's duration.

If you don't see what you need, you can always fall back to a manual change.

## 7. Durations and Expiration

When you create an effect, you can set a duration on the effect's parent Item:

- **Rounds / Turns** — tracked via combat. When combat ends, the system automatically deletes Effect items whose duration is measured in rounds, so you don't end up with stale buffs lingering in your inventory.
- **Seconds, Minutes, Hours, Days** — tracked via Foundry's world time. The Effect Panel updates as time passes and effects expire on their own.
- **Focus** — lasts as long as the caster maintains concentration; never auto-expires by time.
- **Permanent / Unlimited** — never expire.
- **Instant** — applies once and is done.

The Effect Panel will show remaining duration where applicable, and effects with elapsed time are removed automatically as world time advances.

## 8. The Effect Panel

When you control a token, the **Effect Panel** appears on the right side of the canvas. It groups what's affecting the actor into:

- **Conditions** — currently-applied status conditions (icons match the standard token-HUD conditions).
- **Temporary Effects** — Effect items with explicit durations (spell buffs, potions, situational consumables).
- **Passive Effects** — bonuses from items, talents, magic items, etc. (this group can be hidden via system settings if you prefer a less cluttered panel).

Interactions:

- **Left click** an entry — view its description / chat card.
- **Ctrl + click** — open the underlying effect for editing.
- **Right click** — remove the effect (with confirmation).
- The panel itself can be dragged to a new position on the canvas.

The panel refreshes automatically when effects are added, removed, toggled, or as world time advances.

## 9. Conditions and the Token HUD

Conditions are a special case of Effect items, sourced from the **Conditions** compendium pack shipped with the system. You apply them in any of the usual ways:

- Drag a condition from the compendium onto a token or actor sheet.
- Use the **token HUD status tray** (the row of icons that appears when you select a token) — Shadowdark's conditions are mapped to those icons.
- Apply them programmatically from a chat card, macro, or roll outcome.

Each condition is itself an Item with one or more embedded Active Effects describing its mechanical impact (e.g. *Drained* reducing rolls, *Asleep* setting various flags). Removing the condition Item removes its effects automatically.

## 10. Putting It Together — Worked Examples

### Example 1 — A +1 Longsword

1. Duplicate the standard Longsword item (or open your custom magic Longsword).
2. Tick **Magic Item** on the item sheet, identify the item, and equip it.
3. Open the **Effects** tab.
4. From the predefined dropdown, add **Weapon Attack Bonus** with value `1`.
5. Add **Weapon Damage Bonus** with value `1`.

Because both effects use the *"this specific weapon"* attribute keys, they only apply when the longsword is the weapon being rolled.

### Example 2 — A Talent: "Eagle-Eyed" (+1 Ranged Attack)

1. Open the talent Item.
2. Effects tab → Predefined dropdown → **Ranged Attack Bonus**, value `1`.
3. Drag the talent onto your character.

The bonus applies globally to ranged attacks while the talent is on the sheet. Removing the talent removes the bonus.

### Example 3 — A Spell That Buffs an Ally

1. Author a spell whose effect should be a temporary +2 to AC for 10 minutes.
2. Spell Item → Effects tab → add an **Effect** item or an embedded effect with **AC Bonus** value `2`, duration `10 minutes`.
3. When the spell resolves, drag the resulting effect onto the target's actor (or use the spell's chat-card "apply" button if available).

The buff appears in the target's Effect Panel under Temporary Effects and disappears after ten minutes of world time.

### Example 4 — A Torch as a Light Source

1. Open the Torch item.
2. Effects tab → Predefined dropdown → **Light Source**.
3. The system asks you which light template to use; pick *Torch*.
4. Set the duration on the Torch (typically 1 hour).

When the torch is lit on a token, the registered template lights the scene and the duration counts down with world time. When it expires, the light goes out automatically.

## 11. Tips, Gotchas and Best Practices

- **Use predefined effects whenever possible.** They map to the system's expected attribute paths and benefit from validation, suppression and translation in tooltips. Manual changes are easy to typo.
- **Don't put effects directly on the Actor.** Always put them on an Item (Talent, magic item, condition, or a generic Effect item) and then put that Item on the Actor. This makes them removable, suppressible and easy to audit.
- **Equip what should be equipped.** A breastplate that isn't equipped won't grant its AC. A magic ring that isn't worn won't grant its bonus.
- **Stashed items are inert.** This is intentional — it lets players carry magic items they aren't currently benefiting from without disabling them on the sheet.
- **Unidentified magic items don't leak.** Players won't get the +1 from an unidentified sword until the GM marks it identified.
- **Mark conditional bonuses as situational.** A +1 vs giants belongs as a situational effect, not a passive one — the per-roll prompt is far less error-prone than remembering when the bonus applies.
- **Numeric fields require deterministic formulas.** Use `floor(@level.value/2)`-style expressions, not dice (`1d6`). If you need a random value, roll it and apply it as a flat number.
- **Round-duration effects clear at end of combat.** Don't put long buffs on a "rounds" duration unless you want them to auto-clear.
- **Check the Effect Panel.** If a bonus isn't applying, the panel is the fastest way to see whether the effect is actually transferring (look in Passive Effects). If it's missing, the parent item is probably stashed, unequipped, or unidentified.

## 12. Where Things Live (for the curious)

For users who want to peek under the hood:

- Predefined effect recipes: [system/src/config.mjs](system/src/config.mjs)
- Custom ActiveEffect class (suppression, validation): [system/src/documents/ActiveEffectSD.mjs](system/src/documents/ActiveEffectSD.mjs)
- Effect creation manager and dialogs: [system/src/system/ActiveEffectsSD.mjs](system/src/system/ActiveEffectsSD.mjs)
- Effect Panel app: [system/src/apps/EffectPanelSD.mjs](system/src/apps/EffectPanelSD.mjs)
- Conditions compendium: [data/packs/conditions.db/](data/packs/conditions.db/)
- Spell Effects compendium: [data/packs/spell-effects.db/](data/packs/spell-effects.db/)
- Talents (with embedded effects) compendium: [data/packs/talents.db/](data/packs/talents.db/)
