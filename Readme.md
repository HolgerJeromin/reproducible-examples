# repo steps

Prepare typescript and typescript-go

```bat
npm install
```

The source file `src/main.ts` contains a triple slash reference to a file in another ts folder (which has a tsconfig project reference):

```ts
/// <reference path="../include/include.ts" preserve="true" />
export const main = 23;
```

Build `src` folder with tsc works without errors:

```bat
.\node_modules\.bin\tsc.cmd --build .\src
```

The resulting d.ts file contains the expected lines:

```ts
/// <reference path="../include/include.d.ts" preserve="true" />
export declare const main = 23;
```

Build `src` folder with tsgo does not show errors either:

```bat
.\node_modules\.bin\tsgo.cmd --build .\src
```

But the resulting d.ts file does not contain the triple slash reference:

```ts
export declare const main = 23;
```
