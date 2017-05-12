# Set up desktop environment

Ebiten requires X Window system and you need to install a window manager like gnome3. See [the official manual](https://www.freebsd.org/doc/handbook/x11-wm.html). Note that you also need to do `pkg install xorg`.

# Install dependencies

Install Go via `pkg` command or [the official site](https://golang.org/). 

```
$ pkg install go1.8
```

Git is required.

```
$ pkg install git
```

OpenAL is required for Ebiten's audio package. Note that the `openal` package is pretty old and doesn't work. Install `openal-soft` instead.

```
$ pkg install openal-soft
```

That's it!

