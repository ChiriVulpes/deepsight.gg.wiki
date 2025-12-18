deepsight.gg provides a number of definitions generated automatically to make development with the Destiny 2 API easier. 

You can access the current versions of the definitions:
- Live at `https://definition.deepsight.gg/*`
- Via a [git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/tree/definitions), useful for including them as a submodule

If you use these, please credit and link to [deepsight.gg](https://deepsight.gg)! It's not actually a requirement, but it would be super appreciated!

# Handling updates/versioning
Versioning is handled via [`manifest.json`](./Manifest).

# Types for Typescript developers
### [Interfaces](./Interfaces)
Interfaces for all the definitions listed below.
### [Enums](./Enums)
Exhaustive enums for all nameable definitions in the Destiny manifest.

# Definitions
### [DeepsightMomentDefinition](./DeepsightMomentDefinition)
A moment in time for Destiny 2 — either an expansion, a season, an additional DLC, or an event.
### [DeepsightItemSourceDefinition](./DeepsightItemSourceDefinition)
Mapping items to their sources, with display properties provided for each source.
### [DeepsightWeaponTypeDefinition](./DeepsightWeaponTypeDefinition)
Display properties for weapon types hashed by `ItemCategoryHashes`, and a list of frames (`InventoryItemHashes`) for each.
### [DeepsightWeaponFrameDefinition](./DeepsightWeaponFrameDefinition)
Display properties for weapon frames hashed by `InventoryItemHashes`, and a list of weapon types (`ItemCategoryHashes`) for each.
### [DeepsightWeaponFoundryDefinition](./DeepsightWeaponFoundryDefinition)
Display properties and the overlay image for every weapon foundry.
### [DeepsightIconDefinition](./DeepsightIconDefinition)
Like Bungie's, but for the icons that they provide through that that are still flattened, such as mods.
### [DeepsightCatalystDefinition](./DeepsightCatalystDefinition)
A definitions file for connecting exotics with their catalyst and related definitions.
### [DeepsightVariantDefinition](./DeepsightVariantDefinition)
A list of "variant groups" — the different versions of each item — and a lookup table for which group items appear in, if any.
### [DeepsightTierTypeDefinition](./DeepsightTierTypeDefinition)
A better version of the Bungie API's `DestinyItemTierTypeDefinition`. (IE, not with weird incorrect names.)
### [DeepsightPlugCategorisation](./DeepsightPlugCategorisation)
Consistent categorisation of 100% of the game's plugs (even really old ones), broken into Categories and Types.
### [DeepsightSocketCategorisation](./DeepsightSocketCategorisation)
Consistent categorisation of items' sockets based on the plug categorisation of the plugs listed for the socket.
### [DeepsightDropTableDefinition](./DeepsightDropTableDefinition)
Details on what items drop from where, down to the encounter, with knowledge of challenge rotations & drop rotations.
### [DeepsightCollectionsDefinition](./DeepsightCollectionsDefinition)
Weapons & armour from each "moment", deduped and sorted into their respective buckets.
### [DeepsightAdeptDefinition](./DeepsightAdeptDefinition)
A list of all adept items, linking to their base version. Includes only items that appear in `DeepsightCollectionsDefinition`.
### [DeepsightSocketExtendedDefinition](./DeepsightSocketExtendedDefinition)
Extended/missing information from the Bungie API manifest. Right now, only special "reward" perks for exotic class items.
### [DeepsightBreakerTypeDefinition](./DeepsightBreakerTypeDefinition)
A list of all items and perks that can stun champions. This is not exhaustive, skipping over inconsistent items or perks.
### [DeepsightItemDamageTypesDefinition](./DeepsightItemDamageTypesDefinition)
A list of items that intrinsically have multiple damage types, for example exotic weapons that can switch between firing modes.
### [DeepsightEmblemDefinition](./DeepsightEmblemDefinition)
All emblem items and their associated display information & a generated `backgroundColor` field from a custom algorithm.
### [DeepsightStats](./DeepsightStats)
Miscellaneous global data that isn't explicitly provided by the API, such as the current power floor.
### [DeepsightWallpaperDefinition](./DeepsightWallpaperDefinition)
A list of wallpapers & screenshots for each moment.

## Deprecated Definitions
### [DeepsightVendorDefinition](./DeepsightVendorDefinition)
Details for vendors with rotating stock, sourced from a vendors response. All components are mapped to proper spots. This doesn't currently get updated, don't trust it.

