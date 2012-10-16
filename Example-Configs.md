# Example Slate Configs

## User Configs
* [Jigish's own .slate file](https://github.com/jigish/dotfiles/blob/master/slate)
* [@dmacdougall's .slate file](https://github.com/dmacdougall/dotfiles/blob/master/.slate)

## Inline Examples

### Layout Definition Tricks
```
### use '|' and '>' in layout definitions
### eg. hide only the second instance of chrome but resize and move both
layout 2monitors 'Google Chrome':SORT_TITLE     ${1-main} | ${2-right} > hide current

### hide all instances of an app
layout 2monitors 'Mail':REPEAT                  resize +0 +0 > hide current

### hide the second instance of an app
layout 2monitors 'Mail':SORT_TITLE              resize +0 +0 > show current | resize +0 +0 > hide current
```

### Sequence Chains
```
### use sequences, focus, and pipes to switch 2 vertically split windows back and forth
bind 4:ctrl sequence push left bar-resize:screenSizeX/2 > focus right > push right bar-resize:screenSizeX/2 > push left > push right | push left
```

### Moving

### Resizing

### Focusing

### Automagic Stuff