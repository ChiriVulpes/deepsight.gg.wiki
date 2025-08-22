<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightIconDefinition.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightIconDefinition.json)</sup>  
A companion to the [Bungie API's `DestinyIconDefinition`](https://bungie-net.github.io/#/components/schemas/Destiny.Definitions.Items.DestinyIconDefinition).

When grabbing an icon by its icon hash, first check the DeepsightIconDefinition component — there may be more layers available here.

Currently, DeepsightIconDefinition exclusively covers mod icons, which are still flattened in Bungie's DestinyIconDefinition.

Example:
```json
"941476219": {
	"hash": 941476219,
	"foreground": "/image/generated/icon/941476219.png",
	"background": "/image/png/mod/mod_empty.png",
	"secondaryBackground": "/image/png/mod/mod_enhanced_overlay.png",
	"specialBackground": "/image/png/mod/mod_fragile_overlay.png",
	"highResForeground": "",
	"index": 6169,
	"redacted": false,
	"blacklisted": false
}
```