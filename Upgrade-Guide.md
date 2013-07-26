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

## ch.Positioner

### Options
* Removed `reposition` option.
* Removed `element` option; use `target`.
* Removed `context` option; use `reference`.
* Removed `points` option; use `side` and `align`. 
* Removed `offset` option; use `offsetX` and `offsetY`.
* Added `positioned` option.

### Methods
* Added `refresh()` method (standalone version).
* Removed `position('refresh')` from [Popovers](#popover); use `refreshPosition()`.

### Example

#### Old
```js
var positioned = new ch.Positioner({
    'element': '#element',
    'context': '#context',
    'points': 'lt rt',
    'offset': '10 0'
});
```
#### New
```js
var positioned = new ch.Positioner({
    'target': $('#element'),
    'reference': $('#reference'),
    'offsetX': 10,
    'offsetY': 0,
    'side': 'center',
    'align': 'center',
    'positioned': 'fixed'
});
```

## ch.Viewport
The viewport has been redesigned to ease viewport management.

### Options
* Removed `element` option; use `$el`.
* Added `orientation` option.

### Methods
* Removed `getOffset()` method; use `calculateOffset()`.
* Removed `getSize()` method; use `calculateDimensions()`.
* Removed `getPosition()` method; use `offsetTop`, `offsetBottom`, `offsetRight` or `offsetLeft` options.
* Added `calculateOrientation()` method.
* Added `inViewport()` method.
* Added `isVisible()` method.
* Added `refresh()` method.
* Added `ch.EventEmitter` methods: `on()`, `once()`, `off()`, `emit()`, `listener()`.

### Events
* Added `ch.onresize` event.
* Added `ch.onscroll` event.

## ch.Calendar

### Properties
* Removed `type` property; use `name`.
* Removed `element` property; use `$container`.

### Methods
* Removed `reset()` method.
* Removed `today()` method; use `getToday()`.
* Removed `to()` method; use `setTo()`.
* Removed `from()` method; use `setFrom()`.
* Removed `next()` method; use `nextMonth()` or `nextYear()` methods.
* Removed `prev()` method; use `prevMonth()` or `prevYear()` methods.
* Removed `trigger()` method; use `emit()`.
* Added `listeners()` method.
* Added `require()` method.
* Added `destroy()` method.
* Added `enable()` method.
* Added `disable()` method.

### Events
* Added `nextmonth` event.
* Added `nextyear` event.
* Added `prevmonth` event.
* Added `prevyear` event.

## ch.Countdown

### Properties
* Removed `type` property; use `name`.
* Removed `element` property; use `$trigger`.
* Added `$container` property.

### Methods
* Removed `trigger()` method; use `emit()`.
* Added `listeners()` method.
* Added `require()` method.
* Added `destroy()` method.
* Added `enable()` method.
* Added `disable()` method.

### Events
* Added `exceeded` event.

## ch.DatePicker

### Options
* Removed `points` option; use `side` and `align`.
* Removed `closable` option; use `hiddenby`.

### Properties
* Removed `type` property; use `name`.
* Removed `element` property; use `$field`.
* Added `$trigger` property.

### Methods
* Removed `trigger()` method; use `emit()`.
* Added `listeners()` method.
* Added `require()` method.
* Added `destroy()` method.
* Added `enable()` method.
* Added `disable()` method.

### Events
* Added `show` event.
* Added `hide` event.
* Added `next` event.
* Added `prev` event.
* Added `reset` event.

### Examples

#### Old
```js
$('#element').datePicker({
    'format': 'MM/DD/YYYY',
    'selected': '2011/12/25',
    'from': '2010/12/25',
    'to': '2012/12/25',
    'monthsNames': ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
    'weekdays': ['Su', 'Mo', 'Tu', 'We', 'Thu', 'Fr', 'Sa'],
    'closable': 'click',
    'points': 'lt lt'
});
```
#### New
```js
$('#element').datePicker({
    'format': 'MM/DD/YYYY',
    'selected': '2011/12/25',
    'from': '2010/12/25',
    'to': '2012/12/25',
    'monthsNames': ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
    'weekdays': ['Su', 'Mo', 'Tu', 'We', 'Thu', 'Fr', 'Sa'],
    'hiddenby': 'pointers-only',
    'side': 'bottom',
    'align': 'center'
});
```
## ch.Expandable

### Options
* Removed `open` option.
* Added `toggle` option.
* Added `content` option.
* Added `container` option.

#### Old
```js
$('#element').expandable({
    'open': true
});
```
#### New

```js
$('#element').expandable().show();

// or

$('#element').expandable({
    'toggle': true,
    'content': 'Some content!',
    'container': $('#container')
});
```

### Properties
* Removed `element` property; use `$trigger`.
* Removed `type` property; use `name`.
* Added `$container` property.

### Methods
* Removed `isActive()` method; use `isShown()`.
* Removed `trigger()` method; use `emit()`.
* Added `listeners()` method.
* Added `require()` method.
* Added `destroy()` method.
* Added `enable()` method.
* Added `disable()` method.
* Added `content()` method.

### Events
* Removed `contentLoad` event; use `contentdone`.
* Removed `contentError` event; use `contenterror`.
* Added `contentloading` event.

## ch.Tooltip

### Options
* Removed `classes`; use `addClass`.
* Removed `points`; use `side` and `align`.
* Removed `offset`; use `offsetX` and `offsetY`.
* Update `fx:Boolean`; use `fx:Boolean || String`.
* Update `width:Number || String`; use `width:String`.
* Update `height:Number || String`; use `height:String`.
* Added `positioned`.
* Added `waiting`.
* Added `shownby`.
* Added `hiddenby`.

### Properties
* Removed `element`; use `$trigger`.
* Removed `type`; use `name`.
* Added `$container`.

### Methods
* Removed `closable()`.
* Removed `trigger()`; use `emit()`.
* Removed `isActive()`; use `isShown()`.
* Removed `position()`; use `refreshPosition()`.
* Update `width(Number || String)`; use `width(String)`.
* Update `height(Number || String)`; use `height(String)`.
* Added `init()`.
* Added `destroy()`.
* Added `disable()`.
* Added `enable()`.
* Added `listeners()`.
* Added `require()`.

### Events
* Removed `contentload`; use `contentdone`.

### Examples
#### Old
```js
var tooltip = $('<a href="#">').tooltip();
```

#### New
```js
var tooltip = $.tooltip();
```

#### Old
```js
var tooltip = $('selector').tooltip({
    'classes': 'test',
    'points': 'lt lb',
    'offset': '0 10',
    'fx': true,
    'width': 100,
    'height': 50
});
```

#### New
```js
var tooltip = $('selector').tooltip({
    'addClass': 'test',
    'side': 'bottom',
    'align': 'left',
    'offsetX': 0,
    'offsetY': 10,
    'fx': 'fadeIn',
    'width': '100px',
    'height': '50px',
    'positioned': 'absolute',
    'waiting': '<div class="ch-loading ch-loading-centered"></div>',
    'shownby': 'mouseenter',
    'hiddenby': 'mouseleave'
});
```
