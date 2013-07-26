# Upgrading from 0.x.x to 1.0 [WIP]

## Core (ch)
* Removed `ch.cache` object.
* Removed `ch.debug()` method.
* Removed `ch.version` property.
* Removed `ch.instances` collection.
* Removed `ch.blink` method.
* Removed `ch.keyboard`; use `ch.shortcuts`.
* Removed `ch.Controls` class.
* Removed `ch.Floats` class; use `ch.Popover`.
* Removed `ch.events`; use the followings properties:
  * `ch.onchangelayout`
  * `ch.onkeybackspace`
  * `ch.onkeydownarrow`
  * `ch.onkeyenter`
  * `ch.onkeyesc`
  * `ch.onkeyinput`
  * `ch.onkeyleftarrow`
  * `ch.onkeyrightarrow`
  * `ch.onkeytab`
  * `ch.onkeyuparrow`
  * `ch.onpointerdown`
  * `ch.onpointerenter`
  * `ch.onpointerleave`
  * `ch.onpointermove`
  * `ch.onpointertap`
  * `ch.onpointerup`
  * `ch.onresize`
  * `ch.onscroll`

### ch.support
* Removed `ch.support.fixed`.
* Added `ch.support.fx`.
* Added `ch.support.touch`.

### ch.util
* Removed `ch.util.hasOwn()` method.
* Removed `ch.util.inDom()` method.
* Removed `ch.util.index` property.
* Removed `ch.util.isSelector()` method.
* Removed `ch.util.isTag()` method.
* Removed `ch.util.use()` method.
* Added `ch.util.getOffset(el)` method.
* Added `ch.util.getOuterDimensions(el)` method.
* Added `ch.util.getScroll(el)` method.

## Positioner
* Removed `reposition` option.
* Removed `element` option; use `target`.
* Removed `context` option; use `reference`.
* Removed `points` option; use `side` and `align`. 
* Removed `offset` option; use `offsetX` and `offsetY`.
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

## Viewport
The viewport has been redesigned to ease viewport management.

* Removed `element` option; use `$el`.
* Removed `getOffset()` method; use `calculateOffset()`.
* Removed `getSize()` method; use `calculateDimensions()`.
* Removed `getPosition()` method; use `offsetTop`, `offsetBottom`, `offsetRight` or `offsetLeft` options.
* Added `calculateOrientation()` method.
* Added `orientation` option.
* Added `inViewport()` method.
* Added `isVisible()` method.
* Added `refresh()` method.
* Added `EventEmitter` methods: `on()`, `once()`, `off()`, `emit()`.
* Added `ch.onresize` event.
* Added `ch.onscroll` event.

## Calendar
* Removed `reset()` method.
* Removed `element` property; use `$container`.
* Removed `today()` method; use `getToday()`.
* Removed `to()` method; use `setTo()`.
* Removed `from()` method; use `setFrom()`.
* Removed `next()` method; use `nextMonth()` or `nextYear()` methods.
* Removed `prev()` method; use `prevMonth()` or `prevYear()` methods.
* Removed `trigger()` method; use `emit()`.
* Added `require()` method.
* Added `destroy()` method.
* Added `enable()` method.
* Added `disable()` method.
* Added `nextmonth` event.
* Added `nextyear` event.
* Added `prevmonth` event.
* Added `prevyear` event.

## Countdown
* Removed `element` property; use `$trigger`.
* Removed `trigger()` method; use `emit()`.
* Added `$container` property.
* Added `destroy()` method.
* Added `enable()` method.
* Added `disable()` method.
* Added `exceeded` event.