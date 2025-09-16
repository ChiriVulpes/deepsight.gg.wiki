<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightEmblemDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightEmblemDefinition.json)</sup>  
All emblem items and their associated display information & a generated `backgroundColor` field from a custom algorithm.

The background colour property is calculated by grabbing every pixel colour less than 20% from the edge of the image, then sorting all the colours by lightness, then by hue, then saturation, and then grabbing the colour in the exact middle. This tends to end up getting a midtone of a similar if not exact hue, selecting for primarily the background colour since it excludes the middle 60% of the image.

```ts
export declare interface DeepsightEmblemDefinition {
	hash: InventoryItemHashes;
	displayProperties: DestinyDisplayPropertiesDefinition;
	secondaryIcon: string;
	secondaryOverlay: string;
	secondarySpecial: string;
	backgroundColor: DestinyColor;
	collectibleHash?: CollectibleHashes;
}
```