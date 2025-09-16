<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightSocketExtendedDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightSocketExtendedDefinition.json)</sup>  
Extended/missing information from the Bungie API manifest for item sockets. Right now, this is only used for listing the special "reward" perks for exotic class items.

```ts
export declare interface DeepsightSocketExtendedDefinition {
	hash: InventoryItemHashes;
	sockets: Record<number, DeepsightSocketExtendedEntryDefinition>;
}

export declare interface DeepsightSocketExtendedEntryDefinition {
	rewardPlugItems: DeepsightSocketExtendedPlugItemDefinition[];
}

export declare interface DeepsightSocketExtendedPlugItemDefinition {
	plugItemHash: InventoryItemHashes;
}
```