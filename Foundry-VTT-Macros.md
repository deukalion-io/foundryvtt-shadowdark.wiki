## Add the "dead" Status Effect as an overlay on the Token
`await game.canvas.tokens.controlled[0].actor.toggleStatusEffect("dead", {active: true, overlay: true})`

## Remove all Status Effects from a selected Token

```
const token = canvas.tokens.controlled[0];
if (!token) return ui.notifications.warn("Select a token.");

for (const status of CONFIG.statusEffects) {
    if (token.actor.statuses.has(status.id)) {
        await token.actor.toggleStatusEffect(status.id, { active: false });
    }
}
```