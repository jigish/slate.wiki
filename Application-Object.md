The Application Object is returned by various Slate API functions. This page describes it in detail.

## Description ##

The Application Object represents a currently running application.

## Functions ##

### `pid` ###

Return the Process Identifier of the Application.

```javascript
// assuming app is the Application Object
var pid = app.pid();
```

### `name` ###

Return the Process Identifier of the Application.

```javascript
// assuming app is the Application Object
var name = app.name();
```

### `eachWindow` ###

**Alias:** `ewindow`

Loop over each [window](https://github.com/jigish/slate/wiki/Window-Object) within the Application and run a function for each one.

```javascript
// assuming app is the Application Object
var name = app.eachWindow(function(windowObject) {
  // do something with windowObject
});
```

- `windowObject` - a [window object](https://github.com/jigish/slate/wiki/Window-Object) representing the current window in the loop.

### `mainWindow` ###

**Alias:** `mwindow` or `focusedWindow` or `fwindow`

Return the main [window](https://github.com/jigish/slate/wiki/Window-Object) of the Application or `undefined` if there is none.

```javascript
// assuming app is the Application Object
var mainWindow = app.mainWindow();
```
