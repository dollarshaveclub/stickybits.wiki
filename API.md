# StickyBits API

Stickbits provides an open API for engineers to manage the state of Stickybits items.

----

-  **`Stickybits`** `(constructor function)`
   -  `version` `string`
   -  `userAgent` `string`
   -  `props` `{object}`
      -  `target` `DOM element selector`
      -  `noStyles` `boolean`
      -  `offset` `number`
      -  `parentClass` `string`
      -  `scrollEl` `window || DOM element selector`
      -  `stickyClass`  `string`
      -  `stuckClass` `string`
      -  `useStickyClasses`  `boolean`
      -  `verticalPosition`  `string`
      -  `positionVal`  computed `string`
   -  `els`  `[array]`
   -  `instances`  `[array]`
      - `{object}`
        -  TODO
   -  `.definePosition`  `function`
   -  `.addInstance`  `function`
   -  `.getClosestParent`  `function`
   -  `.computeScrollOffsets  `function`
   -  `.toggleClasses`  `function`
   -  `.removeClass`  `function`
   -  `.removeInstance`  `function`
   -  `.cleanup`  `function`