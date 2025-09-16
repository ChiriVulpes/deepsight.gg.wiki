<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightCollectionsDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightCollectionsDefinition.json)</sup>  
Weapons & armour from each "moment", deduped and sorted into their respective buckets.

```ts
export declare interface DeepsightCollectionsDefinition {
	hash: MomentHashes;
	buckets: Partial<Record<InventoryBucketHashes, InventoryItemHashes[]>>;
}

export declare type DeepsightCollectionsDefinitionManifest = Partial<Record<MomentHashes, DeepsightCollectionsDefinition>>;
```