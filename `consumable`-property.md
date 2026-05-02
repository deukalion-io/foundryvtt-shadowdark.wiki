## `consumable` property

The `consumable` property provides a per-Item "uses" layer. This has application for single-use physical items (e.g. rations, iron spikes), n/day Talents (e.g. _Omen_, _Demonic Possession_, many others), and multi-use custom magic items.

The schema would reside in the `itemFields.mjs` mixin. A `consumable.mjs` helper module, accessible to macros, sheets, etc., would hold methods that operate on that data (e.g. `consume()`, `recharge()`). These methods should just perform data adjustments: callers perform the actions and make decisions about the results.

The new consumable field will absorb:
- `PhysicalItemSD#quantity` --> `consumable.quantity`
- `ClassAbilitySD#uses.available/max` --> `consumable.uses.available/max`
- `PhysicalItemSD#isAmmunition` --> `!!consumable.ammoClass`

### Ammunition

- `ammoClass` becomes an enum on `CONFIG`: "arrow", "crossbow-bolt", "sling-bullet", etc. Any items with `consumable.ammoClass` === "arrow", regardless of Item name, are use candidates for a bow.
- Spear drops `isAmmunition: true`.

## Schema
```
export const consumable = () => ({
  consumable: new fields.SchemaField({
    quantity: new fields.NumberField({ integer: true, initial: 1, min: 0 }),
    uses: new fields.SchemaField({
      available: new fields.NumberField({ integer: true, initial: 1, min: 0 }),
      max:       new fields.NumberField({ integer: true, initial: 1, min: 1 }),
    }),
    ammoClass: new fields.StringField({
      initial: "",
      choices: ["", ...Object.keys(CONFIG.SHADOWDARK.AMMO_CLASSES)],
    }),
    onEmpty:  new fields.StringField({ initial: "keep", choices: [...] }),
    recharge: new fields.StringField({ initial: "never", choices: [...] }),
    convertTo: new fields.DocumentUUIDField(),
  }),
});
```