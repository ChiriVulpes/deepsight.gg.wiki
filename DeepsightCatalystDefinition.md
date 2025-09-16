<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightCatalystDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightCatalystDefinition.json)</sup>  
A definitions file for connecting exotics with their catalyst and related definitions.
```ts
declare interface DeepsightCatalystDefinition {
	hash: InventoryItemHashes
	record: RecordHashes
	primaryObjectiveHashes: ObjectiveHashes[]
	progressDescription: string
}
```