## What is a UUID? Where do I find it?

A UUID (Universal Unique Identifier) is the computer name of an individual thing (technically _Document_, e.g., Actor, Item, Journal, etc.) in Foundry. UUIDs can be used in Active Effects and Macros to reference those entities in your game. Examples:
- Actor.FxQrl7ZQCZZ3i6cT
- Compendium.shadowdark.languages.Item.EP8NdjL8B5xXK7u9
- JournalEntry.JcWSKvs3qnWJfHqb

To copy an entity's UUID to your clipboard, click the "passport" icon in the sheet header:

<img width="463" height="334" alt="uuid" src="https://github.com/user-attachments/assets/09f49057-f9e8-4cf9-850a-a64f37def9b3" />

## What's a slugified name?

"Slugifying" text refers to making it lowercase, replacing spaces with hyphens, and removing special characters. This makes it standardized and digestible for processing by code. Active Effect keys expect slugified names for the names of spells, weapons, armor, etc. For example, the key that powers Creeg Greythorn's _Magic Missile Advantage_ ends with the slugified form of the spell:  `system.roll.spell.advantage.magic-missile`.

## What's an Active Effect?

> [!IMPORTANT]
> _Active Effects_ are different from _Effect Items_. See the [comparison here](#Whats-the-difference-between-Effects-and-Active-Effects?).

An Active Effect (AE) is the native Foundry functionality for modifying the nature/attributes/abilities of an Item or Actor in some way: it functions as a container for one or more _changes_. In the Shadowdark system, AEs are wrapped in an Effect Item, but the possibility exists to attach them directly to Actors. When attached to an Item, the Item transfers an AE's changes to the parent Actor whenever the Item is equipped, identified, and not stashed.

Features of Active Effects:
- **You can set multiple changes on an single Active Effect.** A change is a single modification. For example, Jorbin Ironhelm's _Weapon Mastery_ Talent uses a single Active Effect to contain both attack and damage bonuses.
- **You can use them to apply Status Effects.** In fact, when a Status Effect is applied by right-clicking on the token, a new Active Effect is created on and applied to the Actor.
- **You can toggle their active state and designate them situational.** Situational AEs will display in the roll dialog box to be optionally applied to combat rolls (e.g., the Knight of St. Ydris' _Demonic Possession_).

See the [[Active Effects]] page for more details.

## What's the difference between Effects and Active Effects?

Effect Items have been necessary containers for holding Active Effects and extending them with the capacity for _duration_. Under the hood, Spell Effects, Talents, and Magic Items make use of Effect Items, and independent Effects can be created in Items > Create Item.

However in recent versions of Foundry, Active Effect functionality has become more robust, and duration is now a core Active Effect property. The _Active Effect Document_, released with Foundry 14 (2026), makes Active Effects first-class citizens, and render the Effect Item unnecessary. Effect Items will be removed in a future version of the Shadowdark system.

