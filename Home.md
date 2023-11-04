deepsight.gg provides a number of manifests generated automatically to make development with the Destiny 2 API easier. 

You can access the current manifest versions:
- Live at `https://deepsight.gg/manifest/*`
- Via a [git commit](https://github.com/ChiriVulpes/deepsight.gg/tree/manifest), useful for including them as a submodule

If you use these, please credit and link to [deepsight.gg](https://deepsight.gg)! It's not actually a requirement, but it would be super appreciated!

# Handling updates/versioning
Versioning is handled via [`versions.json`](./Versions).

# Manifests
### [DeepsightPlugCategorisation](./DeepsightPlugCategorisation)
Consistent categorisation of 100% of the game's plugs (even really old ones), broken into Categories and Types. All enums start count at 1. All categorisation data is provided both as an enum and a string.
### [DeepsightMomentDefinition](./DeepsightMomentDefinition)
A moment in time for Destiny 2 — either an expansion, a season, an additional DLC, or an event. All are guaranteed names, descriptions, and icons. 
### [DeepsightDropTableDefinition](./DeepsightDropTableDefinition)
Details on what weapons drop from where, down to the encounter, with knowledge of challenge rotations & drop rotations.
### [DeepsightWallpaperDefinition](./DeepsightWallpaperDefinition)
A list of wallpapers & screenshots for each moment.
### [Enums](./Enums)
Exhaustive enums for all nameable definitions in the Destiny manifest.
