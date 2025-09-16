<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightPlugCategorisation.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightPlugCategorisation.json)</sup>  
Consistent categorisation of 100% of the game's plugs (even really old ones), broken into Categories and Types. All enums start count at 1. All categorisation data is provided both as an enum and a string.

The current categories & types are [available here](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightPlugCategorisation.ts).

```ts
declare interface DeepsightPlugCategorisation {
  category: number; // DeepsightPlugCategory enum
  type: number; // enum based on category
  categoryName: string;
  typeName: string;
  fullName: `${string}/${string}`; // categoryname/typename
}
```

# Filtering plugs with Typescript
If you use Typescript and use the [DeepsightPlugCategorisation types](./Interfaces#deepsightplugcategorisation-manifest-types), I would recommend setting up a plug filtering thing with code like the following:

```ts
type PlugCat = DeepsightPlugCategoryName;
type PlugType<CATEGORY extends DeepsightPlugCategory = DeepsightPlugCategory> = DeepsightPlugFullName<CATEGORY>;

namespace PlugType {
	export const None = "None" as const;

	export type Query = PlugCat | PlugType | `=${PlugCat | PlugType}` | `!${PlugCat | PlugType | `=${PlugCat | PlugType}`}`;

	export function check (type?: PlugType, ...fragments: Query[]) {
		if (!type)
			return false;

		let found = false;
		for (let query of fragments) {
			let not = false;
			if (query[0] === "!") {
				not = true;
				query = query.slice(1) as Query;
			} else if (found)
				// already found one and this isn't an inverted check, so skip it
				continue;

			const startsWith = query[0] === "=" ? type === query.slice(1) : type.startsWith(query);
			if (startsWith && not)
				return false;

			found ||= startsWith;
		}

		return found;
	}
}

export { PlugType };
```

This allows you to, given `DeepsightPlugCategorisation` objects:
```ts
// check if a plug is a perk, and not a dummy perk
PlugType.check(categorisation.fullName, "Perk", "!Perk/Dummy")

// filter a list of plugs to ones that are in the cosmetic category, and aren't exactly cosmetic ornaments
// this would allow through Cosmetic/OrnamentDefault
plugs.filter(plug =>
  PlugType.check(DeepsightPlugCategorisation[plug.plugItemHash]?.fullName, "Cosmetic", "!=Cosmetic/Ornament"))
```