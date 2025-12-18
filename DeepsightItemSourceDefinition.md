<sup>**SOURCE DEFINITIONS:** [latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightItemSourceDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightItemSourceDefinition.json) &nbsp; /// &nbsp; **ITEM SOURCES:** [latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightItemSourceListDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightItemSourceListDefinition.json)</sup>  
For displaying in a user-friendly way where specific items can be acquired. Useful for newer players that want older items.

This does *not* cover items that are sourced from legacy raids and dungeons — use [DeepsightDropTableDefinition](https://github.com/ChiriVulpes/deepsight.gg/wiki/DeepsightDropTableDefinition) for that.


```ts
export declare const enum DeepsightItemSourceType {
	CommanderZavalaLegacyGear,
	LordShaxxLegacyGear,
	DrifterLegacyGear,
	Saint14LegacyGear,
	BansheeFocusedDecoding,
	BansheeFeatured,
	ExoticKioskLegacyGear,
	VanguardOpsActivityReward,
	PinnacleOps,
	CrucibleOpsActivityReward,
	TrialsOfOsiris,
	ArmsWeekEvent,
	SolsticeEvent,
	Kepler,
	HeavyMetalEvent,
	IronBannerEvent,
	XurStrangeGear,
	ValusSaladinLegacyGear,
	FestivalOfTheLost,
	CallToArmsEvent,
	LawlessFrontier,
	Renegades,
	TheEdgeOfFate,
	FireAndIce,
	TheDawning,
	TheDesertPerpetual,
	TheDesertPerpetualEpic,
	Equilibrium,
	SeasonLawless,
	SeasonReclamation,
	Heliostat,
	// note that more are added regularly so this documentation is probably out of date
}

export declare const enum DeepsightItemSourceCategory {
	Vendor,
	ActivityReward,
	EventReward,
	Destination,
	EventVendor,
	Campaign,
	ExoticMission,
	Raid,
	Dungeon,
	SeasonPass,
}

export declare interface DeepsightItemSourceListDefinition {
	hash: number
	sources: DeepsightItemSourceType[]
}

export declare interface DeepsightItemSourceDefinition {
	hash: DeepsightItemSourceType
	category: DeepsightItemSourceCategory
	rotates?: true
	event?: EventCardHashes
	displayProperties: DeepsightDisplayPropertiesDefinition
}
```