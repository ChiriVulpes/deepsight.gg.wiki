<sup>**SOURCE DEFINITIONS:** [latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightItemSourceDefinition.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightItemSourceDefinition.json) &nbsp; /// &nbsp; **ITEM SOURCES:** [latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightItemSourceListDefinition.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightItemSourceListDefinition.json)</sup>  
For displaying in a user-friendly way where specific items can be acquired. Useful for newer players that want older items.

This does *not* cover items that are sourced from raids and dungeons — use [DeepsightDropTableDefinition](https://github.com/ChiriVulpes/deepsight.gg/wiki/DeepsightDropTableDefinition) for that.


```ts
export declare const enum DeepsightItemSourceType {
	CommanderZavalaLegacyGear,
	LordShaxxLegacyGear,
	DrifterLegacyGear,
	Saint14LegacyGear,
	BansheeFocusedDecoding,
	BansheeFeatured,
	ExoticKioskLegacyGear,
	VanguardOps,
	PinnacleOps,
	CrucibleOps,
	TrialsOfOsiris,
	ArmsWeekEvent,
	SolsticeEvent,
}

export declare const enum DeepsightItemSourceCategory {
	Vendor,
	ActivityReward,
	EventReward,
}

export declare interface DeepsightItemSourceListDefinition {
	hash: number
	sources: DeepsightItemSourceType[]
}

export declare interface DeepsightItemSourceDefinition {
	hash: DeepsightItemSourceType
	category: DeepsightItemSourceCategory
	rotates?: true
	displayProperties: DeepsightDisplayPropertiesDefinition
}
```