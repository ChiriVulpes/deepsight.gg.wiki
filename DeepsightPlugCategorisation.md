<sup>[latest git commit](https://github.com/ChiriVulpes/deepsight.gg/blob/manifest/DeepsightPlugCategorisation.json) // [live on deepsight.gg](https://deepsight.gg/manifest/DeepsightPlugCategorisation.json)</sup>  
Consistent categorisation of 100% of the game's plugs (even really old ones), broken into Categories and Types. All enums start count at 1. All categorisation data is provided both as an enum and a string.

The current categories & types are viewable [in the enums here](https://github.com/ChiriVulpes/deepsight.gg/blob/main/tasks/manifest/plugtype/DeepsightPlugCategorisation.ts).

```ts
declare interface DeepsightPlugCategorisation {
  category: number; // DeepsightPlugCategory enum
  type: number; // enum based on category
  categoryName: string;
  typeName: string;
}
```