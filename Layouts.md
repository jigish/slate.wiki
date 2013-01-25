Layouts are used to describe a set of operations that run together that you can reference in the [`layout`](https://github.com/jigish/slate/wiki/Operations#wiki-layout) operation and the [`slate.default`](https://github.com/jigish/slate/wiki/JavaScript-Configs#wiki-slate-default) function. This page describes them in detail.

## Usage

### Layouts are created using the [`slate.layout`](https://github.com/jigish/slate/wiki/JavaScript-Configs#wiki-slate-layout) function ###

```javascript
var name = slate.layout(name, {
  app : params,
  app : params,
  ...
});
```

### Layouts are used in the [`slate.default`](https://github.com/jigish/slate/wiki/JavaScript-Configs#wiki-slate-default) function ###

```javascript
slate.default(screenConfig, layoutName);
```

This will cause the layout with the name `layoutName` to be activated when Slate sees the screen configuration described by `screenConfig`.

### Layouts can also be used in the [`slate.operation`](https://github.com/jigish/slate/wiki/JavaScript-Configs#wiki-slate-operation) function along with the [`layout`](https://github.com/jigish/slate/wiki/Operations#wiki-layout) operation ###

```javascript
var layoutOperation = slate.operation("layout", layoutName);
```

This will create an operation that activates the layout with the name `layoutName`.

## Description

