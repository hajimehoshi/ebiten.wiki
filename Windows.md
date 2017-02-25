See [[installation]].

Compilation requires a C compiler like GCC to compile third party libraries used by Ebiten. You would need C compiler like [MinGW](http://www.mingw.org/) or [TDM GCC](http://tdm-gcc.tdragon.net/download) on Windows. TDM GCC is much easier than others so far.

# Install Git

You can get [the official installer](https://git-scm.com/download/win). Git is required before `go get`.

# Install C compiler

A C compiler is also required before `go get`.

## MinGW

Get the installer from [MinGW](http://www.mingw.org/) and install it, then set `%PATH%` environment variable.

You also can get MinGW via [Scoop](http://scoop.sh/).

## TDM GCC (recommended)

Get the installer from [TDM GCC](http://tdm-gcc.tdragon.net/download) and install it. `%PATH%` will be set by the install so you don't have to care.

# Cross Compiling

It is possible to cross-compile Ebiten games for windows, see: [[Cross Compiling]]