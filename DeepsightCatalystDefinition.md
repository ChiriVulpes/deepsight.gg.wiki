<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightCatalystDefinition.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightCatalystDefinition.json)</sup>  
A definitions file for connecting exotics with their catalyst and related definitions.
```ts
declare interface DeepsightCatalystDefinition {
	hash: InventoryItemHashes
	record: RecordHashes
	primaryObjectiveHashes: ObjectiveHashes[]
	progressDescription: string
}
```