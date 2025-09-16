<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightMomentDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightMomentDefinition.json)</sup>  
A moment in time for Destiny 2 — either an expansion, a season, an additional DLC, or an event. All are guaranteed names, descriptions, and icons. These are mostly just definitions for `iconWatermarks`.
```ts
declare interface DeepsightMomentDefinition {
	hash: number;
	id: string;
	displayProperties: DeepsightDisplayPropertiesDefinition;
	iconWatermark?: string;
	iconWatermarkShelved?: string;
	/**
	 * For events, the event card hash. If there isn't an event card, `true`
	 */
	event?: true | number; // true if the event doesn't have an event card
	expansion?: true;
	season?: number;
	year?: number;
	seasonHash?: number;
	/**
	 * Items that should be associated with this moment, but aren't according to the Destiny manifest (by icon watermark).
	 * You should render these items with this moment's `iconWatermark`.
	 */
	itemHashes?: number[];
}
```