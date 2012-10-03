This page contains instructions to install slate.

## Direct Download

- [Download Here](http://slate.ninjamonkeysoftware.com/Slate.dmg) (Slate.app within a `.dmg`)
- [Or Here](http://slate.ninjamonkeysoftware.com/versions/slate-latest.tar.gz) (Slate.app packaged as `.tar.gz`)

## Using Git

In a terminal (where ${CODE} is the directory where you would like to keep the slate codebase):

```
cd ${CODE}
git clone git://github.com/jigish/slate.git
cd /Applications
cp -r ${CODE}/slate/build/Release/Slate.app .
```

## Upgrading Slate

Versions 1.0.0+ use [Sparkle](http://sparkle.andymatuschak.org/). Just click on the "Check for Updates..." item in the menu.