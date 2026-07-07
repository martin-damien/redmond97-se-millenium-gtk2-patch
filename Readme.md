# GTK2 patch for "Redmond97 SE Millenium"

See [Redmond 97 SE](https://codeberg.org/Sliver_X/Redmond97-SE) for files.

## Why?

Currently, [Lazarus](https://www.lazarus-ide.org/) is compiled with GTK2 and the "inspector" TreeView use
colors that make text unreadable when it lost focus.

![](/before.png)

## This patch

This patch aim to make it readable.

![](/after.png)

## Warning

I haven't tested this correction on a lot of applications. It should stay
readable, but maybe not in certain circonstances.

## How to apply

Assuming you put the theme in your `~/.themes` folder:

```bash
$ ./apply.sh
```