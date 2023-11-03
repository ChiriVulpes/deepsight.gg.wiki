deepsight.gg provides a number of manifests generated automatically to make development with the Destiny 2 API easier. 

You can access the current manifest versions:
- Live at `https://deepsight.gg/manifest/*`
- Via a [git commit](https://github.com/ChiriVulpes/deepsight.gg/tree/manifest), useful for including them as a submodule

If you use these, please credit and link to [deepsight.gg](https://deepsight.gg)! It's not actually a requirement, but it would be super appreciated!

# Manifests
- [DeepsightPlugCategorisation](#DeepsightPlugCategorisation)
- [DeepsightMomentDefinition](#DeepsightMomentDefinition)
- [DeepsightDropTableDefinition](#DeepsightDropTableDefinition)
- [DeepsightWallpaperDefinition](#DeepsightWallpaperDefinition)
## Other stuff:
- [Enums](#Enums)

# Manifest documentation
## versions
<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/versions.json) // [live on deepsight.gg](https://deepsight.gg/manifest/versions.json)</sup>  
The individual versions for all manifests. You can update your copies of the deepsight manifests when this file's contents in general change, or you can update specific components when their version numbers change.

```ts
declare interface DeepsightVersionsDefinition {
  "Destiny2/Manifest": string;
  [key: string]: number;
}
```

## DeepsightPlugCategorisation
<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightPlugCategorisation.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightPlugCategorisation.json)</sup>  
Consistent categorisation of 100% of the game's plugs (even really old ones), broken into Categories and Types. All enums start count at 1. All categorisation data is provided both as an enum and a string.

The current categories & types are viewable [in the enums here](https://github.com/ChiriVulpes/deepsight.gg/blob/main/tasks/manifest/plugtype/DeepsightPlugCategorisation.ts).

```ts
declare interface DeepsightPlugCategorisation {
  category: number; // DeepsightPlugCategory enum
  type: number; // enum based on category
  categoryName: string;
  typeName: string;
}
```

## DeepsightMomentDefinition
<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightMomentDefinition.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightMomentDefinition.json)</sup>  
A moment in time for Destiny 2 — either an expansion, a season, an additional DLC, or an event. All are guaranteed names, descriptions, and icons. These are mostly just definitions for `iconWatermarks`.
```ts
declare interface DeepsightMomentDefinition {
	id: string;
	displayProperties: Partial<DestinyDisplayPropertiesDefinition>;
	iconWatermark?: string;
	/**
	 * For events, the event card hash. If there isn't an event card, `true`
	 */
	event?: true | number; // true if the event doesn't have an event card
	eventCard?: DestinyEventCardDefinition;
	expansion?: true;
	season?: number;
	year?: number;
	seasonHash?: number;
	/**
	 * Items that should be associated with this moment, but aren't according to the Destiny manifest (by icon watermark).
	 * You should render these items with this moment's `iconWatermark`.
	 */
	itemHashes?: number[];
	hash: number; // this field should appear but doesn't yet, it's bugged i'll fix it in a bit
}
```

## DeepsightDropTableDefinition
<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightDropTableDefinition.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightDropTableDefinition.json)</sup>  
Details on what weapons drop from where, down to the encounter, with knowledge of challenge rotations & drop rotations.

As the game's activities aren't very consistent with how they hand out drops, these definitions can cover a lot of different situations, so even with the information it will take a bit to write something that uses it effectively.

```ts
declare interface DeepsightDropTableDefinition {
	/**
	 * `DestinyActivityDefinition` hash.
	 * Refers to the version of the raid that's always available.
	 */
	hash: number;
	/**
	 * `DestinyActivityDefinition` hash.
	 * Refers to the version of the raid that rotates in and has all challenges available (if different.)
	 */
	rotationActivityHash?: number;
	/**
	 * Partial display properties. Not all fields are guaranteed to be provided.
	 */
	displayProperties?: Partial<DestinyDisplayPropertiesDefinition>;
	/**
	 * A drop table used as the base drop table for all encounters. Encounter-specific drop tables may override this.
	 */
	dropTable?: Record<number, DeepsightDropTableDropDefinition>;
	/**
	 * If this activity has encounters, information about them will be here.
	 */
	encounters?: DeepsightDropTableEncounterDefinition[];
	/**
	 * If the activity has a high level variant which drops different loot, it's defined here.
	 */
	master?: DeepsightDropTableMasterDefinition;
	/**
	 * If challenges or drops rotate, this field will be filled.
	 */
	rotations?: DeepsightDropTableRotationsDefinition;
}

declare interface DeepsightDropTableEncounterDefinition {
	/**
	 * Phase hashes are based on data from `characterProgressions.milestones[milestone hash].activities[activity index].phases`
	 */
	phaseHash: number;
	/**
	 * Every encounter is guaranteed to have a partial display properties object.
	 */
	displayProperties: Partial<DestinyDisplayPropertiesDefinition>;
	/**
	 * Determines the way that this encounter's drop table should be applied to the base activity drop table.
	 * - "replace" = this encounter-specific drop table should be used instead of the base drop table.
	 * - "merge" = this encounter-specific drop table should be merged into the base drop table.
	 * If not provided, it should default to "merge". 
	 */
	dropTableMergeStrategy?: "replace" | "merge";
	/**
	 * Encounter-specific drop table.
	 */
	dropTable?: Record<number, DeepsightDropTableDropDefinition>;
}

declare interface DeepsightDropTableMasterDefinition {
	/**
	 * `DestinyActivityDefinition` hash for the master activity.
	 */
	activityHash: number;
	/**
	 * A non-rotating drop table of items from the master activity.
	 */
	dropTable?: Record<number, DeepsightDropTableDropDefinition>;
}

declare interface DeepsightDropTableDropDefinition {
	/**
	 * `DestinyInventoryItemDefinition` hash representing a quest item required for this drop to drop.
	 */
	requiresQuest?: number;
	/**
	 * `DestinyInventoryItemDefinition` hashes representing a list of items required for this drop to drop.
	 */
	requiresItems?: number[];
}

declare interface DeepsightDropTableRotationsDefinition {
	/**
	 * Unix timestamp (ms) of a Destiny reset, referring to the following week's rotation.
	 */
	anchor: number;
	/**
	 * `DestinyInventoryItemDefinition` hashes.
	 * The first drop will be the active drop during the week of the anchor reset, then the next drop the next week,
	 * and so on until all drops are exhausted. At that point, it cycles back to the first drop.
	 */
	drops?: number[];
	/**
	 * `DestinyInventoryItemDefinition` hashes.
	 * The first drop will be the active drop during the week of the anchor reset, then the next drop the next week,
	 * and so on until all drops are exhausted. At that point, it cycles back to the first drop.
	 */
	masterDrops?: number[];
	/**
	 * `DestinyActivityModifierDefinition` hashes.
	 * The first challenge will be the active challenge during the week of the anchor reset, then the next challenge the next week,
	 * and so on until all challenges are exhausted. At that point, it cycles back to the first challenge.
	 */
	challenges?: number[];
}
```

## DeepsightWallpaperDefinition
<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightWallpaperDefinition.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightWallpaperDefinition.json)</sup>  
A list of wallpapers & screenshots for each moment. Some moments do not have wallpapers.

```ts
declare type DeepsightWallpaperDefinition = string[];
```

## Enums
<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/Enums.d.ts) // [live on deepsight.gg](https://deepsight.gg/manifest/Enums.d.ts)</sup>  
Exhaustive enums for all nameable definitions in the Destiny manifest. Similar to DIM's [`generated-enums.ts`](https://github.com/DestinyItemManager/d2-additional-info/blob/master/data/generated-enums.ts) but covers so many more components that it may actually cause your editor performance issues.

It may be useful though in some cases!