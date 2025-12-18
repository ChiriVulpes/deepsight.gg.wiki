<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightWeaponTypeDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightWeaponTypeDefinition.json)</sup>  
Display properties for weapon types hashed by `ItemCategoryHashes`, and a list of frames (`InventoryItemHashes`) for each.

```ts
export declare interface DeepsightWeaponTypeDefinition {
	hash: ItemCategoryHashes
	displayProperties: DestinyDisplayPropertiesDefinition
	frames: InventoryItemHashes[]
}
```