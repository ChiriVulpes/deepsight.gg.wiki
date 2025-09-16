<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightWallpaperDefinition.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightWallpaperDefinition.json)</sup>  
A list of wallpapers & screenshots for each moment. Some moments do not have wallpapers.

```ts
export declare interface DeepsightWallpaperDefinition {
	/**
	 * A `DeepsightMomentDefinition` hash.
	 */
	hash: number;
	/**
	 * Wallpaper URLs. Each is an absolute (full) URL.
	 */
	wallpapers: string[];
}
```