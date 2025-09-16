<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightDropTableDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightDropTableDefinition.json)</sup>  
Details on what weapons drop from where, down to the encounter, with knowledge of challenge rotations & drop rotations.

As the game's activities aren't very consistent with how they hand out drops, these definitions can cover a lot of different situations, so even with the information it will take a bit to write something that uses it effectively.

```ts
export declare interface DeepsightDropTableDefinition {
	/**
	 * `DestinyActivityDefinition` hash.
	 * Refers to the version of the activity that's always available.
	 */
	hash: ActivityHashes
	/**
	 * `DestinyActivityDefinition` hash.
	 * Refers to the version of the activity that rotates in (if different.)
	 * 
	 * In the case of raids, this refers to the activity definition that lists all challenges available.
	 */
	rotationActivityHash?: ActivityHashes
	/**
	 * Partial display properties. Not all fields are guaranteed to be provided.
	 */
	displayProperties?: DeepsightDisplayPropertiesDefinition
	/**
	 * A drop table used as the base drop table for all encounters. Encounter-specific drop tables may override this.
	 */
	dropTable?: Partial<Record<InventoryItemHashes, DeepsightDropTableDropDefinition>>
	/**
	 * If this activity has encounters, information about them will be here.
	 */
	encounters?: DeepsightDropTableEncounterDefinition[]
	/**
	 * If the activity has a high level variant which drops different loot, it's defined here.
	 */
	master?: DeepsightDropTableMasterDefinition
	/**
	 * If challenges or drops rotate, this field will be filled.
	 */
	rotations?: DeepsightDropTableRotationsDefinition
	/**
	 * If this activity is only available for a certain period of time, this specifies what it provides while available:
	 * - "rotator" (ie, repeatable)
	 * - "repeatable" (ie, the newest dungeon)
	 * - "new" (ie, not repeatable, ie, the newest raid)
	 */
	availability?: 'rotator' | 'repeatable' | 'new'
	/**
	 * A datetime string in the ISO format, yyyy-mm-ddThh:mm:ssZ, representing the time when this activity will no longer be available
	 */
	endTime?: ISOString
	/**
	 * The type of activity as a string
	 */
	type: 'nightfall' | 'trials' | 'dungeon' | 'raid' | 'lost-sector' | 'exotic-mission' | 'bonus-focus'
	/**
	 * Partial display properties. Not all fields are guaranteed to be provided.
	 */
	typeDisplayProperties: DeepsightDisplayPropertiesDefinition
	/**
	 * A PGCR image that should override the default one for the activity.
	 */
	pgcrImage?: string
}

export declare interface DeepsightDropTableEncounterDefinition {
	/**
	 * Phase hashes are based on data from `characterProgressions.milestones[milestone hash].activities[activity index].phases`
	 */
	phaseHash?: number
	/**
	 * True if this is a traversal phase (not a real encounter)
	 */
	traversal?: true
	/**
	 * Every encounter is guaranteed to have a partial display properties object.
	 */
	displayProperties: DeepsightDisplayPropertiesDefinition & {
		/**
		 * An alternative title for the encounter, generally wordier.
		 */
		directive?: string
	}
	/**
	 * Determines the way that this encounter's drop table should be applied to the base activity drop table.
	 * - "replace" = this encounter-specific drop table should be used instead of the base drop table.
	 * - "merge" = this encounter-specific drop table should be merged into the base drop table.
	 * If not provided, it should default to "merge". 
	 */
	dropTableMergeStrategy?: 'replace' | 'merge'
	/**
	 * Encounter-specific drop table.
	 */
	dropTable?: Partial<Record<InventoryItemHashes, DeepsightDropTableDropDefinition>>
}

export declare interface DeepsightDropTableMasterDefinition {
	/**
	 * `DestinyActivityDefinition` hash for the master activity.
	 */
	activityHash: ActivityHashes
	/**
	 * A non-rotating drop table of items from the master activity.
	 */
	dropTable?: Partial<Record<InventoryItemHashes, DeepsightDropTableDropDefinition>>
	/**
	 * If this activity is only available for a certain period of time, this specifies what it provides while available:
	 * - "rotator" (ie, repeatable)
	 * - "repeatable" (ie, the newest dungeon)
	 * - "new" (ie, not repeatable, ie, the newest raid)
	 */
	availability?: 'rotator' | 'repeatable' | 'new'
}

export declare interface DeepsightDropTableDropDefinition {
	/**
	 * `DestinyInventoryItemDefinition` hash representing a quest item required for this drop to drop.
	 */
	requiresQuest?: InventoryItemHashes
	/**
	 * `DestinyInventoryItemDefinition` hashes representing a list of items required for this drop to drop.
	 */
	requiresItems?: InventoryItemHashes[]
	/**
	 * `true` if this item is only available for purchase in an end-of-activity cache.
	 */
	purchaseOnly?: true
}

export declare interface DeepsightDropTableRotationsDefinition {
	/**
	 * A datetime string in the ISO format, yyyy-mm-ddThh:mm:ssZ, representing the time the rotations start from.
	 */
	anchor: ISOString
	/**
	 * Whether this rotation is daily or weekly.
	 */
	interval: 'daily' | 'weekly'
	/**
	 * The current index into `drops`, `masterDrops`, and `challenges`. This will no longer be valid when the interval ends.
	 * 
	 * This can't be used directly as an index into the arrays, and must first be normalised to the respective array's length.
	 * IE: `drops[current % drops.length]`
	 */
	current: number
	/**
	 * A datetime string in the ISO format, yyyy-mm-ddThh:mm:ssZ, representing the time the current rotation will change to the next one.
	 */
	next: ISOString
	/**
	 * An array of drop table objects (containing all possible drops) or `DestinyInventoryItemDefinition` hashes (for a single drop).
	 * 
	 * The first item in the array will be the active drop(s) during the week of the anchor reset, then the next drop the next week,
	 * and so on until all drops are exhausted. At that point, it cycles back to the first drop.
	 */
	drops?: (Partial<Record<InventoryItemHashes, DeepsightDropTableDropDefinition>> | InventoryItemHashes)[]
	/**
	 *  An array of drop table objects (containing all possible drops) or `DestinyInventoryItemDefinition` hashes (for a single drop).
	 * 
	 * The first item in the array will be the active drop(s) during the week of the anchor reset, then the next drop the next week,
	 * and so on until all drops are exhausted. At that point, it cycles back to the first drop.
	 */
	masterDrops?: (Partial<Record<InventoryItemHashes, DeepsightDropTableDropDefinition>> | InventoryItemHashes)[]
	/**
	 * `DestinyActivityModifierDefinition` hashes.
	 * The first challenge will be the active challenge during the week of the anchor reset, then the next challenge the next week,
	 * and so on until all challenges are exhausted. At that point, it cycles back to the first challenge.
	 */
	challenges?: ActivityModifierHashes[]
}
```