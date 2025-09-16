<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightBreakerTypeDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightBreakerTypeDefinition.json)</sup>  
A list of all items and perks that can stun champions. This is not exhaustive, skipping over inconsistent items or perks. 

```ts
declare interface DeepsightBreakerTypeDefinition {
	hash: InventoryItemHashes
	sources: BreakerSource[]
	types: BreakerTypeHashes[]
}
```

`types` are what most consumers of this manifest are going to want most of the time, as those are disruption, shield pierce, and stagger.

`sources` are for if you want to know what specifically this item uses in order to perform that stun. See below for a list of breaker sources, and [`DeepsightBreakerSourceDefinition`](https://github.com/ChiriVulpes/deepsight.gg/wiki/DeepsightBreakerTypeDefinition#deepsightbreakersourcedefinition) for their definitions.

As an example, here's the definition for The Bombardiers:
```json
{
	"hash": 1219761634,
	"sources": [
		4,
		11,
		10
	],
	"types": [
		3178805705,
		2611060930
	]
}
```

Its sources are `BreakerSource.Blind`, `BreakerSource.Slow`, and `BreakerSource.Suppress`. Its breaker types are `BreakerTypeHashes.Disruption` and `BreakerTypeHashes.Stagger`.

Here's the current list of sources:
```ts
declare enum BreakerSource {
	None,
	IntrinsicShieldPierce,
	IntrinsicDisruption,
	IntrinsicStagger,
	Blind,
	Jolt,
	Scorch,
	Ignition,
	Radiant,
	VolatileRounds,
	Suppress,
	Slow,
	Freeze,
	StasisCrystal,
	Suspend,
	UnravelingRounds,
}
```  

## `DeepsightBreakerSourceDefinition`
<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightBreakerSourceDefinition.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightBreakerSourceDefinition.json)</sup>  
The definitions for the effects that can cause a champion to be stunned.

```ts
declare interface DeepsightBreakerSourceDefinition {
	hash: BreakerSource
	trait?: TraitHashes
	appliesTraits?: TraitHashes[]
	breakerTypes: BreakerTypeHashes[]
}
```

As an example, here's the definition for `BreakerSource.Slow`:
```json
{
	"hash": 11,
	"trait": 4239423954,
	"appliesTraits": [
		2968599152
	],
	"breakerTypes": [
		2611060930,
		3178805705
	]
}
```

Its trait is `TraitHashes.KeywordsDebuffsStasisSlow`, its "applied" trait is `TraitHashes.KeywordsDebuffsStasisFreeze`, and its breaker types are `BreakerTypeHashes.Disruption` and `BreakerTypeHashes.Stagger`