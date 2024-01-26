<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightVendorDefinition.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightVendorDefinition.json)</sup>  
The vendor response of my account, filtered down to only vendors with rotating stock. Provides display properties, and instead of everything being broken into separate profile components, everything is mapped into the right place.

Example usage:
```ts
const vendors: Partial<Record<VendorHashes, DeepsightVendorDefinition>>;
vendors[VendorHashes.Xur_LocationsLength3]?.location.destinationHash; // either undefined, TheLastCity, EuropeanDeadZone, or ArcadianValley
```

```ts
export declare interface DeepsightVendorDefinition {
	/**
	 * A `DestinyVendorDefinition` hash.
	 */
	hash: VendorHashes;
	/**
	 * Partial display properties. Not all fields are guaranteed to be provided.
	 */
	displayProperties: DeepsightDisplayPropertiesDefinition;
	/**
	 * The current location of the vendor.
	 */
	location: DestinyVendorLocationDefinition;
	/**
	 * An array of `DestinyVendorGroupDefinition` hashes.
	 */
	groups: VendorGroupHashes[];
	categories: DeepsightVendorCategoryEntryDefinition[];
}

export declare interface DeepsightVendorCategoryEntryDefinition extends Omit<DestinyVendorCategoryEntryDefinition, "vendorItemIndexes"> {
	items: DeepsightVendorItemDefinition[];
}

export declare interface DeepsightVendorItemDefinition extends DestinyVendorItemDefinition {
	displayProperties: DestinyDisplayPropertiesDefinition;
	quantity: number;
	overrideNextRefreshDate?: string;
	apiPurchasable?: boolean;
	costs?: DestinyItemQuantity[];
	itemComponent: { [KEY in keyof DestinyItemComponentSetOfint32]: DestinyItemComponentSetOfint32[KEY] extends DictionaryComponentResponse<infer T> ? T : never };
}
```