<sup>[latest git commit](https://github.com/ChiriVulpes/definition.deepsight.gg/blob/definitions/DeepsightSocketCategorisation.json) // [live on deepsight.gg](https://definition.deepsight.gg/DeepsightSocketCategorisation.json)</sup>  
Consistent categorisation of items' sockets based on the plug categorisation of the plugs listed for the socket.

The current categories & types are [available here](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightPlugCategorisation.ts).

```ts
declare interface DeepsightSocketCategorisationDefinition {
	hash: number;
	categorisation: DeepsightSocketCategorisation[];
}

declare interface DeepsightSocketCategorisation {
  category: number; // DeepsightPlugCategory enum
  type: number; // enum based on category
  categoryName: string;
  typeName: string;
  fullName: `${string}/${string}`; // categoryname/typename
}
```

For more information on how plug categorisation works, see the [DeepsightPlugCategorisation](https://github.com/ChiriVulpes/deepsight.gg/wiki/DeepsightPlugCategorisation) manifest.