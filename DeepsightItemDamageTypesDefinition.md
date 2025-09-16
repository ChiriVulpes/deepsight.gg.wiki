<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightItemDamageTypesDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightItemDamageTypesDefinition.json)</sup>  
A list of items that intrinsically have multiple damage types, for example exotic weapons that can switch between firing modes.

```ts
export declare interface DeepsightItemDamageTypesDefinition {
	hash: InventoryItemHashes
	damageTypes: DamageTypeHashes[]
}
```