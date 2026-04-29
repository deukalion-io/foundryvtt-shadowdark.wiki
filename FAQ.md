## What is a UUID? Where do I find it?

A UUID (Universal Unique Identifier) is the computer name of an individual thing (technically _Document_, e.g., Actor, Item, Journal, etc.) in Foundry. UUIDs can be used in Active Effects and Macros to reference those entities in your game. Examples:
- Actor.FxQrl7ZQCZZ3i6cT
- Compendium.shadowdark.languages.Item.EP8NdjL8B5xXK7u9
- JournalEntry.JcWSKvs3qnWJfHqb

To copy an entity's UUID to your clipboard, click the "passport" icon in the sheet header:

<img width="463" height="334" alt="uuid" src="https://github.com/user-attachments/assets/f80b39df-3f43-40fe-9b03-caece279d820" />

## What's a slugified name?

"Slugifying" text refers to making it lowercase, replacing spaces with hyphens, and removing special characters. This makes it standardized and digestible for processing by code. Active Effect keys expect slugified names for the names of spells, weapons, armor, etc. For example, the key that powers Creeg Greythorn's _Magic Missile Advantage_ ends with the slugified form of the spell:  `system.roll.spell.advantage.magic-missile`.

## What's an Effect?

An Effect is a Shadowdark system Item that is a container for one or more of Foundry's [Active Effects](#Whats-an-Active-Effect?). 

Features of Effects:
- **You can set a duration for how long the Effect lasts.** Note that an Effect with a duration of rounds can only be applied in combat. 
- **You can specify the category of the Effect (Effect or Condition).** This is an arbitrary logical distinction made with regard to _duration_: effects are considered to be temporary, conditions ongoing. Functionally, the category simply determines where in the Effects tab of the Player sheet the Effect is displayed.
- **You can add a Effects to Compendiums like any other Item.**

See the [[Effects]] page for more details.

## What's an Active Effect?

An Active Effect (AE) is the native Foundry functionality for modifying the nature/attributes/abilities of an Item or Actor in some way: it functions as a container for one or more _changes_. In the Shadowdark system, AEs are usually wrapped in an [Effect](#Whats-an-Effect?) Item, but can also be applied directly to Actors. When attached to an Item, the Item transfers an AE's changes to the parent Actor whenever the Item is present, equipped, identified, and not stashed.

Features of Active Effects:
- **You can set multiple changes on an single Active Effect.** A change is a single modification. For example, Jorbin Ironhelm's _Weapon Mastery_ Talent uses a single Active Effect to contain both attack and damage bonuses.
- **You can use them to apply Status Effects.** In fact, when a Status Effect is applied by right-clicking on the token, a new Active Effect is created on and applied to the Actor.
- **You can toggle their active state and designate them situational.** Situational AEs will display in the roll dialog box to be optionally applied to combat rolls (e.g., the Knight of St. Ydris' _Demonic Possession_).

See the [[Active Effects]] page for more details.

## What's a Talent?
A Talent is a specific kind of Item offering one or more Active Effects to its possessor. For example, Creeg Greythorn's _Magic Missile Advantage_ Talent provides him with Spellcasting Advantage on Spell. As in the Shadowdark RPG, the source of a Talent can be Ancestry, Class, or Level.