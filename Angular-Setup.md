> **Note:** Stickybits only supports awesome tools like Angular through the documentation and support from great contributors like @AsafAgranat 

# Angular setup

Written by @AsafAgranat [here](https://github.com/dollarshaveclub/stickybits/issues/278)

----

## Example 1:

Here's the code for a working directive in an angular-cli project. Credit to [@Kondi](https://github.com/kondi) for including it first in this [Stackblitz](https://stackblitz.com/edit/angular-stickybits?file=app%2Fstickybits.directive.ts):

1. Install StickyBits with npm or yarn as usual

2. Add the following line to **src/typings.d.ts**:
```
declare module 'stickybits'
```
3. Create the directive **stickybits.directive.ts** (and include it in your module):
```ts
import { Directive, ElementRef } from '@angular/core';
import stickybits from 'stickybits';

@Directive({
  selector: '[sticky-bit]' // or whatever selector you fancy
})
export class StickybitsDirective {
  constructor(elementRef: ElementRef) {
    try {
      const x = stickybits(elementRef.nativeElement, {
        useStickyClasses: true
      });
      console.log('ok', x);
    } catch (e) {
      console.log('error!', e);
    }
  }
}
```
4. Use the directive on your elements:
```html
<div>
    <h2 sticky-bit>This will get stuck!</h2>
    <p>...</p>
</div>
```
And [an example on Stackblitz](https://stackblitz.com/edit/angular-stickybits-directive)

## Example 2:

A more exhaustive directive. It exposes props from Stickybits as inputs, and it destroys itself. Credit to [@cyr-x](https://github.com/cyr-x) for writing it [in this Pastebin](https://pastebin.com/wLgDd1Rn)

```ts
import { Directive, Input, Inject, PLATFORM_ID, SimpleChanges, ElementRef, AfterContentInit, OnChanges, OnDestroy } from "@angular/core";
import { isPlatformBrowser } from "@angular/common";
import stickybits from "stickybits";

@Directive({
    selector: "[stickybits]"
})
export class StickyBitsDirective implements AfterContentInit, OnChanges, OnDestroy {

    private instance: any = null;
    private verticalPosition: string; // 'top' (default) | 'bottom'

    // options
    private stuckClass: string = 'is-stuck';
    private stickyClass: string = 'is-sticky';
    private changeClass: string = 'is-sticky-change';
    private parentClass: string = 'is-sticky-parent'

    // Add/remove classes from element according to it's sticky state
    // this is expensive for the browser - better if can be avoided and remain 'false'
    @Input() useStickyClasses: boolean = false;
    // desired offset from the top of the viewport to which the element will stick
    @Input() stickyOffset: number = 0;
    // Stick the element to the bottom instead of top
    @Input() stickToBottom: boolean = false;

    constructor(
        private element: ElementRef,
        @Inject(PLATFORM_ID) private platformId: string
    ) { }

    ngAfterContentInit() {
        this.init();
    }
    
    ngOnChanges(changes: SimpleChanges) {
        let change = changes.stickybits;
        if (isPlatformBrowser(this.platformId) && change && !change.isFirstChange) {
            if (change.currentValue) {
                this.init();
            } else {
                this.destroy();
            }
        }
    }

    ngOnDestroy() {
        this.destroy();
    }

    private init() {
        this.destroy();
        let element = this.element.nativeElement as HTMLElement;
        if (element) {
            this.instance = stickybits(element, {
                useStickyClasses: this.useStickyClasses,
                stickyBitStickyOffset: this.stickyOffset,
                verticalPosition: this.getVerticalPosition(),
                stuckClass: this.stuckClass,
                stickyClass: this.stickyClass,
                stickyChangeClass: this.changeClass,
                parentClass: this.parentClass
            });
            console.log(this.instance);
        }
    }

    private destroy() {
        if (this.instance) {
            this.instance.cleanup();
            this.instance = null;
        }
    }

    private getVerticalPosition() {
        if (this.stickToBottom) {
            return 'bottom'
        } else {
            return 'top'
        }
    }
}
```