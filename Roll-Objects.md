## `rollConfig`

The table below lists available properties to set on the `rollConfig` object.

| Context | Property | Type | Description/Options
|---------|-----------|------|--------------------
| Actor | actorId | string (UUID) | Rolling Actor (required)
| Actor | itemUuid | string (UUID) | Weapon/Spell/Item being used (optional)
| Actor | targetUuid | string (UUID) | Target Token/Document (optional)
| Roll presentation | type | string | "check" \| "attack" \| "spell" \| "ability"
| Roll presentation | heading | string | Display heading (localization key or plain string)
| Roll presentation | title | string | Secondary title
| Roll presentation | rollMode | string | CONST.DICE_ROLL_MODES: "public" \| "private" \| "blind" \| "self"
| Roll presentation | skipPrompt | boolean | Skip the roll dialog and roll immediately
| Roll presentation | descriptions | ["string"] | Array of HTML description strings shown on card
| Situational effects | situational | ["string (UUID)"] | Available situational effect UUIDs
| Situational effects | selected | ["string (UUID)"] | Chosen situational effect UUIDs (set in dialog)

The `rollConfig` object will also have one of the following sub-objects, depending on roll type:
- `"check": { /* see CheckOptions */ }`
- `"attack": { /* see AttackOptions */ }`
- `"cast": { /* see CastOptions */ }`

// Roll sub-objects (both share rollOptions schema)
"mainRoll": { /* rollOptions */ },
"damageRoll": { /* rollOptions */ }
