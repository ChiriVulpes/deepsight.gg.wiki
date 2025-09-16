<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightVariantDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightVariantDefinition.json)</sup>  
A list of "variant groups" — the different versions of each item — and a lookup table for which group items appear in, if any.
```ts
declare interface DeepsightVariantDefinition {
	variantGroupLookupTable: Partial<Record<InventoryItemHashes, number>>
	groups: DeepsightVariantDefinitionGroup[]
}

declare type DeepsightVariantDefinitionGroup = DeepsightVariantDefinitionEntry[]

declare interface DeepsightVariantDefinitionEntry {
	hash: InventoryItemHashes
	type: DeepsightVariantTag
	moment?: MomentHashes
}

declare type DeepsightVariantTag = (
	| 'dummy'
	| 'generic'
	| 'adept'
	| 'artifice'
	| 'holofoil'
)
```