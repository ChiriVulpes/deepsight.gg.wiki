<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightItemDamageTypesDefinition.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightItemDamageTypesDefinition.json)</sup>  
A list of items that intrinsically have multiple damage types, for example exotic weapons that can switch between firing modes.

```ts
export declare interface DeepsightItemDamageTypesDefinition {
	hash: InventoryItemHashes
	damageTypes: DamageTypeHashes[]
}
```