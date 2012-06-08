This page contains instructions to install slate.

## Using the App Store

[Coming Soon!](https://github.com/jigish/slate/issues/33)

## Using Git

In a terminal (where ${CODE} is the directory where you would like to keep the slate codebase):

```
cd ${CODE}
git clone git://github.com/jigish/slate.git
cd /Applications
ln -s ${CODE}/slate/build/Release/Slate.app
```

To update:

```
cd ${CODE}/slate
git pull
```

## Direct Download from Github

1. Download as a [zip](https://github.com/jigish/slate/zipball/master) or [tarball](https://github.com/jigish/slate/tarball/master)
2. Extract the downloaded archive
3. Copy build/Release/Slate.app to you Applications folder
4. To update, just redo steps 1-3