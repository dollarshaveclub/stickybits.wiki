# Stickybits Quirks 

When trying to make Stickybits work for an application, there are ways that browsers and/or Stickybits have random weirdness. This weirdness may not affect the expected functionality of Stickybits. However, it can cause surprise. This page documents noted surprises by other engineers.

## Custom CSS Classes

Stickbits 2.0 provides the options to add custom CSS classes. Custom CSS classes can beneficial to add specific functionality to Stickybits items for a particular application. If Stickybits is used with custom CSS classes that are empty strings like this `''`, Stickybits will respond with the default.

For reference
```javascript
stickybits('selector', {
  parentClass: ''
})
```
---

