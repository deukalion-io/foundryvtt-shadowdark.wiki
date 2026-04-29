## What's an Active Effect?

An Active Effect (AE) is the native Foundry functionality for modifying the nature/attributes/abilities of an Item or Actor in some way: it functions as a container for one or more _changes_. In the Shadowdark system, AEs are wrapped in an Effect Item, but the possibility exists to attach them directly to Actors. When attached to an Item, the Item transfers an AE's changes to the parent Actor whenever the Item is equipped, identified, and not stashed.

Features of Active Effects:
- **You can set multiple changes on an single Active Effect.** A change is a single modification. For example, Jorbin Ironhelm's _Weapon Mastery_ Talent uses a single Active Effect to contain both attack and damage bonuses.
- **You can use them to apply Status Effects.** In fact, when a Status Effect is applied by right-clicking on the token, a new Active Effect is created on and applied to the Actor.
- **You can toggle their active state and designate them situational.** Situational AEs will display in the roll dialog box to be optionally applied to combat rolls (e.g., the Knight of St. Ydris' _Demonic Possession_).

See the [[Active Effects]] page for more details.

<img width="628" height="167" alt="active-effect-panel" src="https://github.com/user-attachments/assets/8f54984a-68a9-4132-8935-5286792a6a81" />

## Examples
### Know a language
- Key: system.languages
- Change Mode: ADD
- Value: Compendium.shadowdark.languages.Item.hW4BI5ySXhxQiYiV