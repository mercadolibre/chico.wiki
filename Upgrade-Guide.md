# Upgrading from 0.x.x to 1.0 [WIP]

## Positioner
* Removed `element` option; use `target`.
* Removed `context` option; use `reference`.
* Removed `points` option; use `side` and `align`. 
* Removed `offset` option; use `offsetX` and `offsetY`.
* Removed `reposition` option.
* Added `positioned` option.
* Added `refresh()` method (standalone version).
* Removed `position('refresh')` from [Popovers](#popover); use `refreshPosition()`.

**Old:**
```js
var positioned = new ch.Positioner({
    'element': '#element3',
    'context': '#context3',
    'points': 'lt rt',
    'offset': '10 0'
});
```
**New:**
```js
var positioned = new ch.Positioner({
    'target': $('#some-element'),
    'reference': $('#another-element'),
    'offsetX': 10,
    'offsetY': 0,
    'side': 'center',
    'align': 'center',
    'positioned': 'fixed'
});
```

## Viewport (new)
The viewport has been redesigned to ease viewport management. You can get the dimensions of the viewport, offset values, orientation, and beyond.