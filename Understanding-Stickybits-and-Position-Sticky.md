# Understanding Stickybits and Position Sticky

There is confusion around `position: sticky` and `position: fixed`. For a deep dive into `Stickybits`, checkout out this [post on CSS-Tricks](https://css-tricks.com/stickybits-alternative-position-sticky-polyfills/). 

## `Position: fixed` high level

`position: fixed` at a high level, "positions" elements relative to the `browser window`. 

-  It is very well supported. 
-  It has a hard time dealing with a change in positioning, i.e., if it goes from `position: static` and then changes to `position: fixed`.
-  If you want a `position: fixed` element fix within a particular element—it has problems there too.

---

## Common `position: sticky` and `position: fixed` issues

`position: sticky` at a high level, "positions" elements relative to its `parent element`.

-  It is newer and is not as supported as `position: fixed`.
-  It is hard to key an event into a change of when it becomes `sticky`
-  It can have problems when it is `descendent child` (not the `first child`) of its `parent`

## Common Problems with both `position: sticky` and `positon: fixed`

If there is a problem with `position: sticky` or `position: fixed` there are some common things to be aware of.

- Is the "sticky" element a first child of its parent? Can it be?
- Is there a float (`float: left`), clear (`clear: left`) or another positioning that could cause the "sticky" parent to not have it's actual height?

## Relating the above common problems to Stickybits

...in progress (9/28/17)

