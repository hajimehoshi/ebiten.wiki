# Upgrade FreeBSD version to the latest

Sometimes packages installed via `pkg` might not work. Even if you get an iso file from the official site, the version might not be the latest. For example, run this commend to update your FreeBSD to 11.1-RELEASE:

```
freebsd-update -r 11.1-RELEASE upgrade
freebsd-update install
```

You might need to reboot and `freebsd-update install` again.

For more detail, see [the official manual](https://www.freebsd.org/doc/handbook/updating-upgrading-freebsdupdate.html).

# Set up desktop environment

Ebiten requires X Window system and you need to install a window manager like gnome3. See [the official manual](https://www.freebsd.org/doc/handbook/x11-wm.html). Note that you also need to do `pkg install xorg`.

# Set up environment variables

On FreeBSD, `/usr/local/*` is not used by compilers by default. Set up some environment variables.

```
export C_INCLUDE_PATH=/usr/local/include:${C_INCLUDE_PATH}
export CPLUS_INCLUDE_PATH=/usr/local/include:${CPLUS_INCLUDE_PATH}
export LIBRARY_PATH=/usr/local/lib:${LIBRARY_PATH}
```

# Install dependencies

Install Go via `pkg` command or [the official site](https://golang.org/). 

```
$ pkg install go1.9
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

