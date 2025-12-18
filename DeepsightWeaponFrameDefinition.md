<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightWeaponFrameDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightWeaponFrameDefinition.json)</sup>  
Display properties for weapon frames hashed by `InventoryItemHashes`, and a list of weapon types (`ItemCategoryHashes`) for each.

```ts
export declare interface DeepsightWeaponFrameDefinition {
	hash: InventoryItemHashes
	displayProperties: DestinyDisplayPropertiesDefinition
	weaponTypes: ItemCategoryHashes[]
}
```