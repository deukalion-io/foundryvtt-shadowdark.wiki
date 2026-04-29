> [!NOTE]
> Effect Items will be removed in a future version of the Shadowdark system with the arrival of more robust Active Effect functionality in Foundry 14.

> [!IMPORTANT]
> _Active Effects_ are different from _Effect Items_. See the [comparison here](#Whats-the-difference-between-Effects-and-Active-Effects?).

An Effect is a Shadowdark system Item that is a container for one or more of Foundry's [[Active Effects]]. Under the hood, Spell Effects, Talents, and Magic Items make use of Effect Items, and independent Effects can be created in Items > Create Item.

## The Effect Sheet

<img width="682" height="270" alt="new-effect" src="https://github.com/user-attachments/assets/846b4c94-a939-4477-8027-1adb00348735" />

1. **Icon.** Click to change.
2. **Effect Category.** This is an arbitrary logical distinction made with regard to _duration_: effects are considered to be temporary, conditions ongoing. Functionally, the category simply determines what heading the Effect is displayed under in the Effects tab of the Player sheet.
3. **Duration.** Note that an Effect with a duration of rounds can only be applied in combat.
4. **Show token icon.** _Note: Affected by a bug as of v4.0.0._ The intended behaviour is to display the Effect Item's icon on the token. Currently, however, if an Active Effect is added to the Effect, and a Status Condition is added to the Active Effect, that _Active Effect's icon_ will display on the token.
5. **Show on panel**. Show the Effect's icon on the Effects Panel that displays on the upper right of the screen.