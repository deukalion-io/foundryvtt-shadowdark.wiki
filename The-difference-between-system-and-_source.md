Drag Actor "Creeg Greythorn" onto the canvas. Open the character sheet and click *Copy Document UUID* by his name in the upper left. `Actor.GePnhGZOJMMbjg7s` is copied to the clipboard. `Actor` is the _Document Name_, `GePnhGZOJMMbjg7s` is the _Document ID_ (unique within the `Actor` Collection). Your _Document ID_ will be different.

In the Foundry Developer Tools console, enter (using your copied UUID):
```
const creeg = await fromUuid("Actor.GePnhGZOJMMbjg7s")
```
then:
```
creeg
```
and click the dropdown arrow next to `ActorSD`. `creeg`'s properties are revealed. There are a lot! Creeg's a complex guy. Let's use [destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring) to just look at a few:
```
const {name, system, type, statuses} = creeg
```
Now we can type `name` into the console and see it return Creeg's full name. Could also type:
```
creeg.name = 'Martin Rast'
```
and change his name to a well-known thief. It doesn't change automatically in the sheet, so let's force the sheet to re-render:
```
creeg.sheet.render()
```
You'd better change it back before he uses Magic Missile.



