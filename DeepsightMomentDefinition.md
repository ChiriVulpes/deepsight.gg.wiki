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