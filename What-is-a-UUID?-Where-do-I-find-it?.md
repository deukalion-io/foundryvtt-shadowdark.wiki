## What is a UUID? Where do I find it?

A UUID (Universal Unique Identifier) is the computer name of an individual thing (Actor, Item, Journal, etc.) in Foundry. UUIDs can be used in Active Effects and Macros to reference those entities in your game. Examples:
- Actor.FxQrl7ZQCZZ3i6cT
- Compendium.shadowdark.languages.Item.EP8NdjL8B5xXK7u9
- JournalEntry.JcWSKvs3qnWJfHqb

To copy an entity's UUID to your clipboard, click the "passport" icon in the sheet header:

<img width="463" height="334" alt="uuid" src="https://github.com/user-attachments/assets/f80b39df-3f43-40fe-9b03-caece279d820" />

## What is an Effect?

An Effect is a Shadowdark system Item that is a container for one or more [Active Effects](#What-is-an-Active-Effect?). Features of Effects:
- **You can set a duration for how long the Effect lasts.** Note that an Effect with a duration of rounds can only be applied in combat. 
- **You can specify the category of the Effect (Effect or Condition).** This is an arbitrary logical distinction made with regard to _duration_: effects are considered to be temporary, conditions ongoing. Functionally, the category simply determines where in the Effects tab of the Player sheet the Effect is displayed.
- **You can add Effects to Compendiums like all other Items.**

## What is an Active Effect?

An Active Effect is the Foundry 