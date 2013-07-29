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
* Removed `ch.events`; use the followings properties: `ch.onchangelayout`, `ch.onkeybackspace`, `ch.onkeydownarrow`, `ch.onkeyenter`, `ch.onkeyesc`, `ch.onkeyinput`, `ch.onkeyleftarrow`, `ch.onkeyrightarrow`, `ch.onkeytab`, `ch.onkeyuparrow`, `ch.onpointerdown`, `ch.onpointerenter`, `ch.onpointerleave`, `ch.onpointermove`, `ch.onpointertap`, `ch.onpointerup`, `ch.onresize`, `ch.onscroll`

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
new ch.Positioner({
    'element': '#element',
    'context': '#context',
    'points': 'lt rt',
    'offset': '10 0'
});
```
#### New
```js
new ch.Positioner({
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

### Properties
* Removed `element` property; use `$el`.
* Added `orientation` property.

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

### Options
* Removed `onSelect` option; suscribe to the `select` event.
* Removed `onNextMonth` option; suscribe to the `nextmonth` event.
* Removed `onPrevMonth` option; suscribe to the `prevmonth` event.
* Removed `onNextYear` option; suscribe to the `nextyear` event.
* Removed `onPrevYear` option; suscribe to the `prevyear` event.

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
* Removed `onSelect` option; suscribe to the `select` event.
* Removed `points` option; use `side` and `align`.
* Removed `closable` option; use `hiddenby`.

#### Old
```js
$('#element').datePicker({
    'closable': 'click',
    'points': 'lt lt'
});
```
#### New
```js
$('#element').datePicker({
    'hiddenby': 'pointers-only',
    'side': 'bottom',
    'align': 'center'
});
```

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

## ch.Expandable

### Options
* Removed `open` option.
* Removed `onShow` option; suscribe to the `show` event.
* Removed `onHide` option; suscribe to the `hide` event.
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
```

```js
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

## ch.Popover (a.k.a. ch.Floats)

The Popover has been redesigned to be the basic unit of a dialog window. It can be instantiated as a generic widget. Widgets that inherits from Popover, just adds specific functionality.

It also has the ability to be instantiated without the need of an existent element (usually implemented with an `<a>` tag in some Floats):

```js
$.popover();
```

And like any other widget, it can receive an object with options:
```js
$('#element').popover({
    // options
});
```

Widgets that extends functionality from Popover includes **Bubble**, **Layer**, **Modal**, **Zoom**, **Dropdown**, **Tooltip** and **Transition**.

## ch.Layer

The Layer has been redesigned to share most of its code (and its public API) with widgets with similar behavior.

Also, we added the ability to instantiate a Layer without the need of an existent element (usually implemented with an `<a>` tag):

#### Old
```js
$('<a>').layer();
```

#### New
```js
$.layer();
```

### Options
* Removed `onShow` option; suscribe to the `show` event.
    ```js
    $.layer().on('show', function () {});
    ```
* Removed `onHide` option; suscribe to the `hide` event.
    ```js
    $.layer().on('hide', function () {});
    ```
* Removed `onContentLoad` option; suscribe to the `contentdone` event.
    ```js
    $.layer().on('contentdone', function () {});
    ```
* Removed `onContentError` option; suscribe to the `contenterror` event.
    ```js
    $.layer().on('contenterror', function () {});
    ```
* Removed `classes` option; use `addClass`.
* Removed `points` option; use `side` and `align`.
* Removed `offset` option; use `offsetX` and `offsetY`.
* Removed `event` option; use `shownby`.
* Removed `closable` option; use `hiddenby`.
* Removed `closeButton` option; the Close button appears with `'hiddenby': 'button-only'` or `'hiddenby': 'all'` options.
* Update `fx:Boolean` option; use `fx:Boolean || String`.
* Update `width:Number || String` option; use `width:String`.
* Update `height:Number || String` option; use `height:String`.
* Added `positioned` option.
* Added `waiting` option.

#### Old
```js
$('#element').layer({
    'classes': 'test',
    'points': 'lt lb',
    'offset': '0 10',
    'event': 'click',
    'closable': 'button',
    'closeButton': true,
    'fx': true,
    'width': 100,
    'height': 50
});
```

#### New
```js
$('#element').layer({
    'addClass': 'test',
    'side': 'bottom',
    'align': 'left',
    'offsetX': 0,
    'offsetY': 10,
    'shownby': 'mouseenter',
    'hiddenby': 'button-only',
    'fx': 'fadeIn',
    'width': '100px',
    'height': '50px',
    'positioned': 'absolute',
    'waiting': '<div class="ch-loading ch-loading-centered"></div>'
});
```

### Properties
* Removed `element` property; use `$trigger`.
* Removed `type` property; use `name`.
* Added `$container` property.

### Methods
* Removed `closable()` method.
* Removed `trigger()` method; use `emit()`.
* Removed `isActive()` method; use `isShown()`.
* Removed `position()` method; use `refreshPosition()`.
* Update `width(Number || String)` method; use `width(String)`.
* Update `height(Number || String)` method; use `height(String)`.
* Added `init()` method.
* Added `enable()` method.
* Added `destroy()` method.
* Added `disable()` method.
* Added `listeners()` method.
* Added `require()` method.
* Added `constructor()` method.

### Events
* Removed `contentLoad` event; use `contentdone`.
* Removed `contentError` event; use `contenterror`.
* Added `contentloading` event.

## ch.Tooltip

The Tooltip has been redesigned to share most of its code (and its public API) with widgets with similar behavior.

Also, we added the ability to instantiate a Tooltip without the need of an existent element (usually implemented with an `<a>` tag):

#### Old
```js
$('<a>').tooltip();
```

#### New
```js
$.tooltip();
```

### Options
* Removed `onShow` option; suscribe to the `show` event.
    ```js
    $.tooltip().on('show', function () {});
    ```
* Removed `onHide` option; suscribe to the `hide` event.
    ```js
    $.tooltip().on('hide', function () {});
    ```
* Removed `onContentLoad` option; suscribe to the `contentdone` event.
    ```js
    $.tooltip().on('contentdone', function () {});
    ```
* Removed `onContentError` option; suscribe to the `contenterror` event.
    ```js
    $.tooltip().on('contenterror', function () {});
    ```
* Removed `classes` option; use `addClass`.
* Removed `points` option; use `side` and `align`.
* Removed `offset` option; use `offsetX` and `offsetY`.
* Update `fx:Boolean` option; use `fx:Boolean || String`.
* Update `width:Number || String` option; use `width:String`.
* Update `height:Number || String` option; use `height:String`.
* Added `positioned` option.
* Added `waiting` option.
* Added `shownby` option.
* Added `hiddenby` option.

#### Old
```js
$('#element').tooltip({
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
$('#element').tooltip({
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

### Properties
* Removed `element` property; use `$trigger`.
* Removed `type` property; use `name`.
* Added `$container` property.

### Methods
* Removed `closable()` method.
* Removed `trigger()` method; use `emit()`.
* Removed `isActive()` method; use `isShown()`.
* Removed `position()` method; use `refreshPosition()`.
* Update `width(Number || String)` method; use `width(String)`.
* Update `height(Number || String)` method; use `height(String)`.
* Added `init()` method.
* Added `enable()` method.
* Added `destroy()` method.
* Added `disable()` method.
* Added `listeners()` method.
* Added `require()` method.

### Events
* Removed `contentLoad` event; use `contentdone`.
* Removed `contentError` event; use `contenterror`.
* Added `contentloading` event.

## ch.Modal

The Modal has been redesigned to share most of its code (and its public API) with widgets with similar behavior.

Also, we added the ability to instantiate a Modal without the need of an existent element (usually implemented with an `<a>` tag):

#### Old
```js
$('<a>').modal();
```

#### New
```js
$.modal();
```

### Options
* Removed `onShow` option; suscribe to the `show` event.
    ```js
    $.modal().on('show', function () {});
    ```
* Removed `onHide` option; suscribe to the `hide` event.
    ```js
    $.modal().on('hide', function () {});
    ```
* Removed `onContentLoad` option; suscribe to the `contentdone` event.
    ```js
    $.modal().on('contentdone', function () {});
    ```
* Removed `onContentError` option; suscribe to the `contenterror` event.
    ```js
    $.modal().on('contenterror', function () {});
    ```
* Removed `classes` option; use `addClass`.
* Removed `points` option; use `side` and `align`.
* Removed `offset` option; use `offsetX` and `offsetY`.
* Removed `closable` option; use `hiddenby`.
* Removed `closeButton` option; the Close button appears with `'hiddenby': 'button-only'` or `'hiddenby': 'all'` options.
* Update `fx:Boolean` option; use `fx:Boolean || String`.
* Update `width:Number || String` option; use `width:String`.
* Update `height:Number || String` option; use `height:String`.
* Added `positioned` option.
* Added `waiting` option.

#### Old
```js
$('#element').modal({
    'classes': 'test',
    'points': 'lt lb',
    'offset': '0 10',
    'closable': 'button',
    'closeButton': true,
    'fx': true,
    'width': 100,
    'height': 50
});
```

#### New
```js
$('#element').modal({
    'addClass': 'test',
    'side': 'bottom',
    'align': 'left',
    'offsetX': 0,
    'offsetY': 10,
    'shownby': 'mouseenter',
    'hiddenby': 'button-only',
    'fx': 'fadeIn',
    'width': '100px',
    'height': '50px',
    'positioned': 'absolute',
    'waiting': '<div class="ch-loading ch-loading-centered"></div>'
});
```

### Properties
* Removed `element` property; use `$trigger`.
* Removed `type` property; use `name`.
* Added `$container` property.

### Methods
* Removed `closable()` method.
* Removed `trigger()` method; use `emit()`.
* Removed `isActive()` method; use `isShown()`.
* Removed `position()` method; use `refreshPosition()`.
* Update `width(Number || String)` method; use `width(String)`.
* Update `height(Number || String)` method; use `height(String)`.
* Added `init()` method.
* Added `enable()` method.
* Added `destroy()` method.
* Added `disable()` method.
* Added `listeners()` method.
* Added `require()` method.
* Added `constructor()` method.

### Events
* Removed `contentLoad` event; use `contentdone`.
* Removed `contentError` event; use `contenterror`.
* Added `contentloading` event.

## ch.Tabs

### Options
* Removed `onSelect` option; suscribe to the `select` event.
* Removed `onContentLoad` option; suscribe to the `contentdone` event.
* Removed `onContentError` option; suscribe to the `contenterror` event.
* Removed `selected` option; use `shown`.

#### Old
```js
$('#element').tabs({
    'selected': 2
});
```
#### New

```js
$('#element').tabs({
    'shown': 2
});
```

### Properties
* Removed `element` property; use `$container`.
* Removed `children` collection; use `tab`.
* Removed `type` property; use `name`.
* Added `$panel` property.
* Added `$triggers` property.

### Methods
* Removed `isActive()` method; use `isShown()`.
* Removed `trigger()` method; use `emit()`.
* Removed `select()` method; use `show()`.
* Added `listeners()` method.
* Added `require()` method.
* Added `destroy()` method.
* Added `enable()` method.
* Added `disable()` method.
* Added `content()` method.
* Added `getShown()` method.

### Events
* Removed `contentLoad` event; use `contentdone`.
* Removed `contentError` event; use `contenterror`.
* Added `contentloading` event.
* Added `select` event.

## ch.Menu

### Options
* Removed `onSelect` option; suscribe to the `select` event.
* Removed `selected` option; use `shown`.

#### Old
```js
$('#element').menu({
    'selected': 2
});
```
#### New

```js
$('#element').menu({
    'shown': 2
});
```

### Properties
* Removed `element` property; use `$container`.
* Removed `type` property; use `name`.
* Added `fold` collection.

### Methods
* Removed `trigger()` method; use `emit()`.
* Removed `select()` method; use `show()`.
* Added `listeners()` method.
* Added `require()` method.
* Added `destroy()` method.
* Added `enable()` method.
* Added `disable()` method.
* Added `content()` method.
* Added `hide()` method.