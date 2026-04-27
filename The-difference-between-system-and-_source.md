Drag Actor "Creeg Greythorn" onto the canvas. Open the character sheet and click *Copy Document UUID* by his name in the upper left. `Actor.GePnhGZOJMMbjg7s` is copied to the clipboard. `Actor` is the _Document Name_, `GePnhGZOJMMbjg7s` is the _Document ID_ (unique within the [Actor](https://foundryvtt.com/api/classes/foundry.documents.Actor.html) [Collection](https://foundryvtt.com/api/classes/foundry.utils.Collection.html)). Your _Document ID_ will be different.

In the Foundry Developer Tools console, enter (using your copied UUID):
```
const creeg = await fromUuid("Actor.GePnhGZOJMMbjg7s")
```
then:
```
creeg
```
and click the dropdown arrow next to `ActorSD`. `creeg`'s properties are revealed. There are a lot! Creeg's a complex guy. We just want to look at few:
```
creeg.name
```
gives us his full name. We could type:
```
creeg.name = 'Martin Rast'
```
and change his name to an infamous thief. It doesn't change automatically in the character sheet, so let's re-render it:
```
creeg.sheet.render()
```
We'd better change it back before he casts Magic Missile.
```
creeg.name = "Creeg Greythorn"; creeg.sheet.render()
```
---
Let's look at `system`. 
