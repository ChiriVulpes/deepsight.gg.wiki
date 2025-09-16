<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightTierTypeDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightTierTypeDefinition.json)</sup>  
A better version of the [Bungie API's `DestinyItemTierTypeDefinition`](https://bungie-net.github.io/#/components/schemas/Destiny.Definitions.Items.DestinyItemTierTypeDefinition).

It includes all of the properties in the Bungie API `DestinyItemTierTypeDefinition`, plus the following:

```ts
export interface DeepsightTierTypeDefinition {
	/**
	 * A `DestinyItemTierTypeDefinition` hash.
	 */
	hash: number;
	/**
	 * The `TierType` of this tier, as appears in `DestinyInventoryItemDefinition`'s `inventory.tierType`.
	 */
	tierType: number;
	/**
	 * Partial display properties. Not all fields are guaranteed to be provided.
	 */
	displayProperties: DeepsightDisplayPropertiesDefinition;
}
```