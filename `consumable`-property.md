## `consumable` property

The `consumable` property provides a per-Item "uses" layer. This has application for single-use physical items (e.g. rations, iron spikes), n/day Talents (e.g. _Omen_, _Demonic Possession_, many others), and multi-use custom magic items.

The schema would reside in the `itemFields.mjs` mixin and a `consumable.mjs` helper module would hold the methods that operate on that data (e.g. `consume()`, `recharge()`), accessible to macros, sheets, etc. These methods should just perform data adjustments: callers make decisions about the results.

##

### Quantity

```
export default class ClassAbilitySD extends BaseItemSD {
	static defineSchema() {
		const schema = {
			ability: new fields.StringField({
				initial: "",
				choices: CONFIG.SHADOWDARK.ABILITY_KEYS,
				blank: true,
			}),
			group: new fields.StringField(),
			dc: new fields.NumberField({ integer: true, initial: 10, min: 0 }),
			limitedUses: new fields.BooleanField({initial: false}),
			loseOnFailure: new fields.BooleanField({initial: true}),
			lost: new fields.BooleanField({initial: false}),
			uses: new fields.SchemaField({
				available: new fields.NumberField({ integer: true, initial: 0, min: 0 }),
				max: new fields.NumberField({ integer: true, initial: 0, min: 0 }),
			}),
		};

		return Object.assign(super.defineSchema(), schema);
	}
}
```