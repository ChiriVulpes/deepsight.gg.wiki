<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/versions.json) // [live on deepsight.gg](https://deepsight.gg/manifest/versions.json)</sup>  
The individual versions for all manifests. You can update your copies of the deepsight manifests when this file's contents in general change, or you can update specific components when their version numbers change.

```ts
declare interface DeepsightVersionsDefinition {
  "Destiny2/Manifest": string;
  deepsight: number;
  [manifest: string]: number;
}
```
