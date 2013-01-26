This page describes Slate operations.

- [The Operation Object](#wiki-the-operation-object)
- [Free Form Operations](#wiki-free-form-operations)
- [`move`](#wiki-move)
- [`resize`](#wiki-resize)
- [`push`](#wiki-push)
- [`nudge`](#wiki-nudge)
- [`throw`](#wiki-throw)
- [`corner`](#wiki-corner)
- [`shell`](#wiki-shell)
- [`hide`](#wiki-hide)
- [`show`](#wiki-show)
- [`toggle`](#wiki-toggle)
- [`focus`](#wiki-focus)
- [`chain`](#wiki-chain)
- [`sequence`](#wiki-sequence)
- [`layout`](#wiki-layout)
- [`snapshot`](#wiki-snapshot)
- [`delete-snapshot`](#wiki-delete-snapshot)
- [`activate-snapshot`](#wiki-activate-snapshot)
- [`hint`](#wiki-hint)
- [`grid`](#wiki-grid)
- [`relaunch`](#wiki-relaunch)
- [`undo`](#wiki-undo)
- [`switch`](#wiki-switch)

## <a name="the-operation-object"/>The Operation Object ##

Using the method `slate.operation` will return an Operation object. This object can be used as a reference in other operations or APIs.

#### Basic Example ####

```javascript
var hide = slate.operation("hide", { "app" : "all" });
slate.bind("pad2:ctrl", hide);
```

Will bind `pad2+ctrl` to the `hide` operation.

#### Functions ####

##### `run` #####

Run the operation. If the operation is performed on a window, it will be performed on the currently focused window.

```javascript
var hide = slate.operation("hide", { "app" : "all" });
slate.bind("pad1:ctrl", function() { slate.log("hello"); hide.run(); });
```

Will bind `pad1+ctrl` to display "hello" to the OS X debug log and then run the `hide` operation.

##### `duplicate` #####

**Alias:** `dup`

Duplicate the operation overriding the given parameters (keeping the parameters that are not given the same as the operation).

```javascript
var cornerTopLeft = slate.operation("corner", {
  "direction" : "top-left",
  "width" : "screenSizeX/2",
  "height" : "screenSizeY/2"
});
var cornerTopRight = cornerTopLeft.dup({ "direction" : "top-right" });
slate.bind("1:ctrl", cornerTopLeft);
slate.bind("2:ctrl", cornerTopRight);
```

Will bind `1+ctrl` to move the currently focused window into the top-left corner and resize it to a quarter of the screen. This will also bind `2+ctrl` to move the currently focused window into the top-right corner and resize it to a quarter of the screen.

## <a name="free-form-operations"/>Free Form Operations ##

#### Run a JavaScript Function ####

This is not technically an operation, but you can bind a JavaScript function to a keystroke. The function will have one parameter: the currently focused [window object](https://github.com/jigish/slate/wiki/Window-Object).

```javascript
slate.bind(keystroke, function(windowObject) {
  // do something with windowObject
});
```

- `win` - the currently focused [window object](https://github.com/jigish/slate/wiki/Window-Object).

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="move"/>`move` ##

#### Move/Resize the window any which way ####

```javascript
var move = slate.operation("move", {
  "x" : topLeftX,
  "y" : topLeftY,
  "width" : width,
  "height" : height,
  "screen" : screen
});
```

- `topLeftX` - top left x coordinate of the window's desired position. can be a String [Expression](https://github.com/jigish/slate/wiki/Expressions), a Number or a function that returns one of them.
- `topLeftY` - top left y coordinate of the window's desired position. can be a String [Expression](https://github.com/jigish/slate/wiki/Expressions), a Number or a function that returns one of them.
- `width` - width of the window's desired position. can be a String [Expression](https://github.com/jigish/slate/wiki/Expressions), a Number or a function that returns one of them.
- `height` - height of the window's desired position. can be a String [Expression](https://github.com/jigish/slate/wiki/Expressions), a Number or a function that returns one of them.
- `screen` - (optional) the reference to the screen of the window's desired position. If this is not specified, it will default to the screen the window is currently on. Can be a String reference, screen object, or a function that returns a String reference. Check [this page](https://github.com/jigish/slate/wiki/Screen-Object) for more information about screen objects and screen references.

#### Example ####

```javascript
var move = slate.operation("move", {
  "x" : screenOriginX,
  "y" : screenOriginY,
  "width" : 100,
  "height" : 100,
  "screen" : "1"
});
slate.bind("pad1:ctrl", move);
```

Will bind the keystroke ctrl+numpad1 to moving the window to the screen at index `1` with top-left coordinate `screenOriginX,screenOriginY` and size `100,100`

**Note:** Remember to offset with `screenOriginX` in your `topLeftX` and `screenOriginY` in your `topLeftY` when using the `screen` option (or when using multiple screens in general) or your move operation will offset from the default origin `(0,0)` which is the origin of screen `0`.

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="resize"/>`resize` ##

#### Resize the window ####

```javascript
var resize = slate.operation("resize", {
  "width" : width,
  "height" : height,
  "anchor" : anchor
});
```

- `width` - amount to resize width either as a percent or a hard value (e.g. `"+10%"` or `"-100"`). can be a String or a function that returns a String.
- `height` - amount to resize height either as a percent or a hard value (e.g. `"+10%"` or `"-100"`). can be a String or a function that returns a String.
- `anchor` - (optional) which corner to anchor on. can be a String with one of `"top-left"`, `"top-right"`, `"bottom-left"`, `"bottom-right"` or a function that returns on of them. default is `"top-left"`.

#### Example ####

```javascript
var resize = slate.operation("resize", {
  "width" : "+10%",
  "height" : "+0"
});
slate.bind("right:ctrl", move);
```

Will bind the keystroke ctrl+rightarrow to increase the width the current window by `10%` of the current screen size.

**Note:** ctrl+rightarrow is used by default in Mac OS X by spaces. Be sure to turn these bindings off if you want to use them in Slate.

#### Available Configs ####

Global configs and:
- [`resizePercentOf`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-resizePercentOf)

## <a name="push"/>`push` ##

#### Push the window to the edge of the screen ####

```javascript
var push = slate.operation("push", {
  "direction" : direction,
  "style" : style,
  "screen" : screen
});
```

- `direction` - The direction to push the window. can be a String with one of `"top"`, `"up"`, `"bottom"`, `"down"`, `"left"`, `"right"` or a function that returns one of them.
- `style` - (optional) How to push the window. can be a String with one of `"none"`, `"center"`, `"bar"`, `"bar-resize:expression"` or a function that returns one of them. default is `"none"`.
- `screen` - (optional) the reference to the screen of the window's desired position. If this is not specified, it will default to the screen the window is currently on. Can be a String reference, screen object, or a function that returns a String reference. Check [this page](https://github.com/jigish/slate/wiki/Screen-Object) for more information about screen objects and screen references.

#### Example ####

```javascript
var push = slate.operation("push", {
  "direction" : "up",
  "style" : "bar-resize:screenSizeY/2"
});
slate.bind("up:alt,ctrl", push);
```

Will bind the keystroke alt-ctrl-uparrow to push the window so that it is aligned with the top of the screen and is resized to form a bar with the height `screenSizeY/2`

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="nudge"/>`nudge` ##

#### Nudge the window in any direction ####

```javascript
var nudge = slate.operation("nudge", {
  "x" : x,
  "y" : y
});
```

- `x` - amount to nudge x either as a percent or a hard value (e.g. `"+10%"` or `"-100"`). can be a String or a function that returns a String.
- `y` - amount to nudge y either as a percent or a hard value (e.g. `"+10%"` or `"-100"`). can be a String or a function that returns a String.

#### Example ####

```javascript
var nudge = slate.operation("nudge", {
  "x" : "-100",
  "y" : "+0"
});
slate.bind("left:ctrl,shift", nudge);
```

Will bind the keystroke ctrl-shift-leftarrow to nudge the window `100` pixels to the left

#### Available Configs ####

Global configs and:
- [`nudgePercentOf`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-nudgePercentOf)

## <a name="throw"/>`throw` ##

#### Throw the window to any screen's origin ####

```javascript
var throw = slate.operation("throw", {
  "x" : topLeftX,
  "y" : topLeftY,
  "width" : width,
  "height" : height,
  "screen" : screen
});
```

- `screen` - the reference to the screen of the window's desired position. Can be a String reference, screen object, or a function that returns a String reference. Check [this page](https://github.com/jigish/slate/wiki/Screen-Object) for more information about screen objects and screen references.
- `topLeftX` - (optional) top left x coordinate of the window's desired position. can be a String [Expression](https://github.com/jigish/slate/wiki/Expressions), a Number or a function that returns one of them. defaults to `"screenOriginX"`.
- `topLeftY` - (optional) top left y coordinate of the window's desired position. can be a String [Expression](https://github.com/jigish/slate/wiki/Expressions), a Number or a function that returns one of them. defaults to `"screenOriginY"`.
- `width` - (optional) width of the window's desired position. can be a String [Expression](https://github.com/jigish/slate/wiki/Expressions), a Number or a function that returns one of them. defaults to `"windowSizeX"`.
- `height` - (optional) height of the window's desired position. can be a String [Expression](https://github.com/jigish/slate/wiki/Expressions), a Number or a function that returns one of them. defaults to `"windowSizeY"`.

#### Example ####

```javascript
var throw = slate.operation("throw", {
  "screen" : "1",
  "width" : "screenSizeX",
  "height" : "screenSizeY"
});
slate.bind("pad1:alt,ctrl", throw);
```

Will bind the keystroke alt-ctrl-numpad1 to throw the window to the 2nd screen and resize it to fit that screen

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="corner"/>`corner` ##

#### Move/Resize the window into a corner ####

```javascript
var corner = slate.operation("corner" {
  "direction" : direction,
  "width" : width,
  "height" : height,
  "screen" : screen
});
```

- `direction` - the direction of the corner to move the window to. can be a String with one of `"top-left"`, `"top-right"`, `"bottom-left"`, `"bottom-right"`.
- `width` - (optional) width of the window's desired position. can be a String [Expression](https://github.com/jigish/slate/wiki/Expressions), a Number or a function that returns one of them. defaults to `"windowSizeX"`.
- `height` - (optional) height of the window's desired position. can be a String [Expression](https://github.com/jigish/slate/wiki/Expressions), a Number or a function that returns one of them. defaults to `"windowSizeY"`.
- `screen` - (optional) the reference to the screen of the window's desired position. If this is not specified, it will default to the screen the window is currently on. Can be a String reference, screen object, or a function that returns a String reference. Check [this page](https://github.com/jigish/slate/wiki/Screen-Object) for more information about screen objects and screen references.

#### Example ####

```javascript
var corner = slate.operation("corner", {
  "direction" : "top-left",
  "width" : "screenSizeX/2",
  "height" : "screenSizeY/2"
});
slate.bind("1:ctrl", corner);
```

Will bind the keystroke ctrl-1 to move the window to the top-left corner and resize it to 1/4 of the screen.

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="shell"/>`shell` ##

#### Execute a shell command ####

```javascript
var shell = slate.operation("shell", {
  "command" : command,
  "wait" : waitForExit,
  "path" : workingDirectory
});
```

- `command` - the shell command to run. must be a String or a function that returns a String. e.g. `"/bin/echo hi"`.
- `waitForExit` - (optional) if `true`, block slate until the shell command exits. must be `undefined`, a Boolean or a function that returns a Boolean.
- `workingDirectory` - (optional) the inital working directory to use when starting the command. must be `undefined`, a String or a function that returns a String. e.g. `"~/code"`.

#### Example ####

```javascript
var shell = slate.operation("shell", {
  "command" : "/opt/local/bin/mvim",
  "wait" : true,
  "path" : "~/code"
});
slate.bind("1:ctrl", shell);
```

Will bind the keystroke ctrl-1 to run the command `/opt/local/bin/mvim` with the current working directory of `~/code`. Slate will also block until the command is done. Note that you may **not** use the tilda home directory shortcut within the command itself, it is only allowed within the path.

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="hide"/>`hide` ##

#### Hide one or more applications ####

```javascript
var hide = slate.operation("hide", {
  "app" : applications
});
```

- `applications` - the list of applications to hide. can be a String with a single application name, an Array with multiple application name Strings or a Function that returns one of them. You may also specify `"current"`, `"all"`, or `"all-but:'APP_NAME'"` for the application name. `"current"` will apply to the currently focused application, `"all"` will apply to all open applications and `"all-but:'APP_NAME'"` will apply to all open applications except `APP_NAME`. Note that when trying to hide `"all"` it will not work as intended because OS X will not allow every visible app to be hidden. Hiding `"all"` will hide all apps but OS X will auto-show one of the apps that were hidden.

#### Example ####

```javascript
var hide = slate.operation("hide", {
  "app" : ["iTerm", "Google Chrome"]
});
slate.bind("1:ctrl", hide);
```

Will bind the keystroke ctrl-1 to hide iTerm and Google Chrome.

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="show"/>`show` ##

#### Show one or more applications ####

```javascript
var show = slate.operation("show", {
  "app" : applications
});
```

- `applications` - the list of applications to show. can be a String with a single application name, an Array with multiple application name Strings or a Function that returns one of them. You may also specify `"current"`, `"all"`, or `"all-but:'APP_NAME'"` for the application name. `"current"` will apply to the currently focused application, `"all"` will apply to all open applications and `"all-but:'APP_NAME'"` will apply to all open applications except `APP_NAME`.

#### Example ####

```javascript
var show = slate.operation("show", {
  "app" : ["iTerm", "Google Chrome"]
});
slate.bind("1:ctrl", show);
```

Will bind the keystroke ctrl-1 to show (unhide) iTerm and Google Chrome.

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="toggle"/>`toggle` ##

#### Toggle one or more applications ####

```javascript
var toggle = slate.operation("toggle", {
  "app" : applications
});
```

- `applications` - the list of applications to show. can be a String with a single application name, an Array with multiple application name Strings or a Function that returns one of them. You may also specify `"current"`, `"all"`, or `"all-but:'APP_NAME'"` for the application name. `"current"` will apply to the currently focused application, `"all"` will apply to all open applications and `"all-but:'APP_NAME'"` will apply to all open applications except `APP_NAME`. Note that when trying to toggle `"all"` it will may not work as intended because OS X will not allow every visible app to be hidden. If at any point during the toggling all apps become hidden, OS X will auto-show one of the apps that were hidden.

#### Example ####

```javascript
var toggle = slate.operation("toggle", {
  "app" : ["iTerm", "Google Chrome"]
});
slate.bind("1:ctrl", toggle);
```

Will bind the keystroke ctrl-1 to toggle iTerm and Google Chrome. Toggle meaning if the individual application is currently hidden it will be shown and if it is currently shown it will be hidden.

**Note:** If you specify current in this toggle operation it will not toggle properly because after the current application is hidden, it is no longer the current application anymore.

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="focus"/>`focus` ##

#### Focus a window in a direction or from an application ####

```javascript
var focus = slate.operation("focus", {
  // only one of these is required. if both are specified it will use app.
  "direction" : direction,
  "app" : app
});
```

- `direction` - the direction to focus. can be a String with one of `"right"`, `"left"`, `"up"`, `"above"`, `"down"`, `"below"`, `"behind"` or a function that returns one of them.
- `app` - an app name. can be a String or a function that returns a String.

#### Examples ####

```javascript
var focus = slate.operation("focus", {
  "direction" : "above"
});
slate.bind("1:ctrl", focus);
```

Will bind the keystroke ctrl-1 to focus the window Slate finds to be above the currently focused window (from any application). Minimized and hidden windows are ignored. Also, `"up"` and `"above"` are the same. `"down"` and `"below"` are also the same.

```javascript
var focus = slate.operation("focus", {
  "app" : "iTerm"
});
slate.bind("1:ctrl", focus);
```

Will bind the keystroke ctrl-1 to focus the main window of the application iTerm. The main window is the last focused window of that application.

#### Available Configs ####

Global configs and:
- [`focusCheckWidth`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-focusCheckWidth)
- [`focusCheckWidthMax`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-focusCheckWidthMax)
- [`focusPreferSameApp`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-focusPreferSameApp)

## <a name="chain"/>`chain` ##

### Chain multiple operations to one binding ###

```javascript
var chain = slate.operation("chain", {
  "operations" : operations
});
```

- `operations` - an Array containing a list of Operations (except hint, grid, and switch) or functions

#### Example ####

```javascript
var pushUp = slate.operation("push", { "direction" : "up" });
var pushRight = slate.operation("push", { "direction" : "right" });
var pushDown = slate.operation("push", { "direction" : "down" });
var pushLeft = slate.operation("push", { "direction" : "left" });
var chain = slate.operation("chain", {
  "operations" : [
    pushUp,
    function(windowObject) { windowObject.doOperation(pushRight); },
    pushDown,
    pushLeft
  ]
});
slate.bind("1:ctrl", chain);
```

Will bind the keystroke ctrl-1 to push up on the first press, then push right on the second press, then push down on the third press, the push left on the fourth press and rotate back to pushing up on the fifth press (etc).

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="sequence"/>`sequence` ##

#### Activate a sequence of operations in one binding ####

```javascript
var sequence = slate.operation("sequence", {
  "operations" : operations
});
```

- `operations` - an Array of Arrays containing a list of Operations (except hint, grid, and switch) or functions. The operations within each subarray will be performed on the window focused at the time of the execution of the first operation within that subarray.

#### Example ####

```javascript
var focusRight = slate.operation("focus", { "direction" : "right" });
var pushRight = slate.operation("push", { "direction" : "right" });
var pushLeft = slate.operation("push", { "direction" : "left" });
var sequence = slate.operation("sequence", {
  "operations" : [
    [ function(windowObject) { windowObject.doOperation(focusRight); }, pushLeft ],
    [ pushRight ]
  ]
});
slate.bind("1:ctrl", sequence);
```

Will bind the keystroke ctrl-1 to first focus the window to the right, then push the previously focused window to the left, then push the newly focused window to the right.
#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="layout"/>`layout` ##

#### Activate a layout ####

```javascript
var layout = slate.operation("layout", {
  "name" : name
});
```

- `name` - the name of the [layout](https://github.com/jigish/slate/wiki/Layouts) to activate (set using the [`slate.layout`](https://github.com/jigish/slate/wiki/Layouts) function). must be a String or a function that returns a String.

#### Example ####

```javascript
var layout = slate.operation("layout", {
  "name" : "myLayout"
});
slate.bind("1:ctrl", layout);
```

Will bind the keystroke ctrl-l to activate the [layout](https://github.com/jigish/slate/wiki/Layouts) called `myLayout`.

#### Available Configs ####

Global configs and:
- [`layoutFocusOnActivate`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-layoutFocusOnActivate)

## <a name="snapshot"/>`snapshot` ##

#### Create a snapshot of your current window locations ####

```javascript
var snapshot = slate.operation("snapshot", {
  "name" : name,
  "save" : saveToDisk,
  "stack" : isStack
});
```

- `name` - the name of the snapshot to create (used in `delete-snapshot` and `activate-snapshot`). can be a String or a function that returns a String.
- `saveToDisk` - (optional) if `true`, saves the snapshot to disk so Slate will load it when it starts up next. can be `undefined`, a Boolean or a function that returns a Boolean.
- `isStack` - (optional) if `true`, treats this snapshot as stack so you can use this binding multiple times to push snapshots on the stack. if `false` or `undefined` only one snapshot will be stored, overwriting any previous snapshot that existed for this `name`. can be `undefined`, a Boolean or a function that returns a Boolean.

#### Example ####

```javascript
var snapshot = slate.operation("snapshot", {
  "name" : "theName",
  "save" : true,
  "stack" : true
});
slate.bind("1:ctrl", snapshot);
```

Will bind the keystroke ctrl-1 to create a snapshot called `"theName"`, save that snapshot to disk, and treat it as a stack so you can hit the keystroke multiple times to push snapshots onto the stack.

**Note:** There is a menu option to take a snapshot of the current screen configuration.

#### Available Configs ####

Global configs and:
- [`snapshotMaxStackSize`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-snapshotMaxStackSize)

## <a name="delete-snapshot"/>`delete-snapshot` ##

#### Delete a snapshot ####

```javascript
var deleteSnapshot = slate.operation("activate-snapshot", {
  "name" : name,
  "all" : all
});
```

- `name` - the name of the snapshot to delete (same as the name in the `snapshot` operation)
- `all` - (optional) if `true` and the snapshot is a stack (if it isn't a stack, this option is useless), this will delete all snapshots in the stack. if `undefined` or `false`, only delete the top snapshot of the stack. can be `undefined`, a Boolean or a function that returns a Boolean.

#### Example ####

```javascript
var deleteSnapshot = slate.operation("delete-snapshot", {
  "name" : "theName",
  "all" : true,
});
slate.bind("1:ctrl", deleteSnapshot);
```

Will bind the keystroke ctrl-1 to delete the snapshot called `theName` if it exists. This will delete all instances of theName meaning if you have pushed multiple snapshots on the stack, it will completely clear them all.

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="activate-snapshot"/>`activate-snapshot` ##

#### Activate a snapshot ####

```javascript
var activateSnapshot = slate.operation("activate-snapshot", {
  "name" : name,
  "delete" : delete
});
```

- `name` - the name of the snapshot to delete (same as the name in the `snapshot` operation)
- `delete` - (optional) if `true` this will delete the snapshot after activating it (if the snapshot is a stack, it will pop the top snapshot off and keep the rest). if `undefined` or `false` the snapshot will be activated but not deleted. can be `undefined`, a Boolean or a function that returns a Boolean.

#### Example ####

```javascript
var activateSnapshot = slate.operation("activate-snapshot", {
  "name" : "theName",
  "delete" : true,
});
slate.bind("1:ctrl", activateSnapshot);
```

Will bind the keystroke ctrl-1 to activate the snapshot called `theName` if it exists. This will also delete the snapshot (or pop it off the stack if the snapshot is a stack).

**Note:** There is a menu option to activate the snapshot that you may have created using the menu option.

#### Available Configs ####

Global configs and:
- [`snapshotTitleMatch`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-snapshotTitleMatch)

## <a name="hint"/>`hint` ##

#### Show Window Hints (similar to Link Hints in Vimium except for Windows) ####

```javascript
var hint = slate.operation("hint", {
  "characters" : characters
});
```

- `characters` - (optional) a string of characters to be used for the hints. each hint consists of one character. if there are more windows than characters then some windows will not get hints. this string can contain any of the single character [Allowed Keys](https://github.com/jigish/slate/wiki/Keystrokes#wiki-allowed-keys). Letters may be upper case or lower case, but both will be bound to the lowercase letter for the hint. Using upper or lower case only changes how they are displayed. The default string of characters is "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789". can be `undefined`, a String, or a function that returns a String.

#### Example ####

```javascript
var hint = slate.operation("hint", {
  "characters" : "QWERTYUIOP"
});
slate.bind("1:ctrl", hint);
```

Will bind the keystroke ctrl-1 to show Window Hints using the letters `Q`, `W`, `E`, `R`, `T`, `Y`, `U`, `I`, `O`, and `P`.  This will show an overlay in the top-left corner of every window on screen containing one of those letters. While the overlays are showing, if one of those letters is pressed, the corresponding window will be focused. If there are more than 10 windows, some windows will not get hints. Pressing `ESC` or waiting 3 seconds will dismiss the hints.

#### Available Configs ####

Global configs and:
- [`windowHintsBackgroundColor`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsBackgroundColor)
- [`windowHintsWidth`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsWidth)
- [`windowHintsHeight`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsHeight)
- [`windowHintsFontColor`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsFontColor)
- [`windowHintsFontName`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsFontName)
- [`windowHintsFontSize`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsFontSize)
- [`windowHintsDuration`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsDuration)
- [`windowHintsRoundedCornerSize`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsRoundedCornerSize)
- [`windowHintsIgnoreHiddenWindows`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsIgnoreHiddenWindows)
- [`windowHintsTopLeftX`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsTopLeftX)
- [`windowHintsTopLeftY`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsTopLeftY)
- [`windowHintsOrder`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsOrder)
- [`windowHintsShowIcons`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsShowIcons)
- [`windowHintsSpread`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsSpread)
- [`windowHintsSpreadSearchWidth`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsSpreadSearchWidth)
- [`windowHintsSpreadSearchHeight`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsSpreadSearchHeight)
- [`windowHintsSpreadPadding`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-windowHintsSpreadPadding)

## <a name="grid"/>`grid` ##

#### Show a Grid to one-off resize and move windows ####

```javascript
var grid = slate.operation("grid", {
  "grids" : grids
  "padding" : padding
});
```

- `grids` - a hash with the key as a [screen reference](https://github.com/jigish/slate/wiki/Screen-Object) (String reference only, no objects) and the value as a hash that looks like `{ "width" : widthOfGrid, "height" : heightOfGrid }` where `widthOfGrid` and `heightOfGrid` are the width and the height of the grid (number of cells, not absolute size).
- `padding` - (optional) the padding between cells. defaults to `2`. can be an `undefined`, an Integer, or a function that returns an Integer.

#### Example ####

```javascript
var grid = slate.operation("grid", {
  "grids" : {
    "1680x1050" : {
      "width" : 16
      "height" : 9
    },
    "1050x1680" : {
      "width" : 9
      "height" : 16
    }
  },
  "padding" : 5
});
slate.bind("1:ctrl", grid);
```

Will bind the keystroke ctrl-1 to show Grids on each screen. The default width and height are 12. This will set the padding between the cells to be 5. Also, this will change the width and height of the grid on the monitor with the resolution 1680x1050 to 16 and 9 respectively. For the monitor with the resolution 1050x1680, it will set the width to 9 and height to 16. If you have multiple monitors, the Grid that is on the same screen as your mouse pointer will be focused. If you want to use a grid on a different monitor you **must** click it first and then click+drag.

#### Available Configs ####

Global configs and:
- [`gridBackgroundColor`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-gridBackgroundColor)
- [`gridRoundedCornerSize`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-gridRoundedCornerSize)
- [`gridCellBackgroundColor`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-gridCellBackgroundColor)
- [`gridCellSelectedColor`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-gridCellSelectedColor)
- [`gridCellRoundedCornerSize`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-gridCellRoundedCornerSize)

## <a name="relaunch"/>`relaunch` ##

#### Relaunch Slate ####

```javascript
var relaunch = slate.operation("relaunch");
```

#### Example ####

```javascript
var relaunch = slate.operation("relaunch");
slate.bind("1:ctrl", relaunch);
```

Will bind the keystroke ctrl-1 to relaunch Slate. This will also reload the `.slate` and `.slate.js` files from scratch.

#### Available Configs ####

Global configs only. No Operation specific configs available.

## <a name="undo"/>`undo` ##

#### Undo an Operation ####

```javascript
var undo = slate.operation("undo");
```

#### Example ####

```javascript
var undo = slate.operation("undo");
slate.bind("1:ctrl", undo);
```

Will bind the keystroke ctrl-1 to undo the last binding that was triggered. By default you can undo up to the last 10 commands. This can be changed using the `undoMaxStackSize` config. Also, you can only undo movement-based operations. Focus-related operations will not undo.

Global configs and:
- [`undoMaxStackSize`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-undoMaxStackSize)
- [`undoOps`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-undoOps)

## <a name="switch"/>`switch` ##

#### **BETA** - A Better Application Switcher ####

```javascript
var switch = slate.operation("switch");
```

#### Example ####

```javascript
var switch = slate.operation("switch");
slate.bind("tab:cmd", switch);
```

Will disable the default Mac OS X Application switcher and bind the keystroke cmd-tab to a better application switcher. Currently binding the switcher to cmd-tab is a bit buggy because of limitations on OS X's ability to detect cmd-tab keypresses (read: Apple doesn't want you to do that). Binding the switcher to another key combination will work fine.

If you bind any binding to cmd-tab or cmd-shift-tab, Slate will completely disable the default Mac OS X Application switcher!

Global configs and:
- [`switchIconSize`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchIconSize)
- [`switchIconPadding`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchIconPadding)
- [`switchBackgroundColor`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchBackgroundColor)
- [`switchSelectedBackgroundColor`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchSelectedBackgroundColor)
- [`switchSelectedBorderColor`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchSelectedBorderColor)
- [`switchSelectedBorderSize`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchSelectedBorderSize)
- [`switchRoundedCornerSize`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchRoundedCornerSize)
- [`switchOrientation`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchOrientation)
- [`switchSecondsBeforeRepeat`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchSecondsBeforeRepeat)
- [`switchSecondsBetweenRepeat`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchSecondsBetweenRepeat)
- [`switchStopRepeatAtEdge`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchStopRepeatAtEdge)
- [`switchOnlyFocusMainWindow`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchOnlyFocusMainWindow)
- [`switchShowTitles`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchShowTitles)
- [`switchFontColor`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchFontColor)
- [`switchFontName`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchFontName)
- [`switchFontSize`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchFontSize)
- [`switchSelectedPadding`](https://github.com/jigish/slate/wiki/Global-Configs#wiki-switchSelectedPadding)
