See [[installation]].

It is possible to cross-compile ebiten games for Linux, see [[Cross Compiling]]

# Ubuntu

Before installing Ebiten, you might need these libraries:

* libglu1-mesa-dev
* libgles2-mesa-dev
* libxrandr-dev
* libxcursor-dev
* libxinerama-dev
* libxi-dev
* libopenal-dev

To install the dependencies on Ubuntu, run
```sh
$ sudo apt-get install libglu1-mesa-dev libgles2-mesa-dev libxrandr-dev libxcursor-dev libxinerama-dev libxi-dev libopenal-dev
```

Ebiten is tested on Ubuntu Linux x64.

# Fedora

If you wish to install Ebiten on Fedora you need to get dependencies equivalent to those above, if you don't have them already:

```sh
$ sudo dnf install mesa-libGLU-devel mesa-libGLES-devel libXrandr-devel libXcursor-devel libXinerama-devel libXi-devel openal-soft-devel
```
