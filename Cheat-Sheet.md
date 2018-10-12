This cheat sheet describes the essential APIs that are commonly used. For the complete list of the API, see the [GoDoc](https://godoc.org/github.com/hajimehoshi/ebiten).

# General

## `Run`

```go
func Run(f func(*Image) error, width, height int, scale float64, title string) error
```

Run runs the game. `f` is a function which is called at every frame. The argument `(*Image)` is the render target that represents the screen. The screen size is based on the given values (`width` and `height`).

Ebiten tries to call f 60 times a second. In other words, TPS (ticks per second) is 60. This is not related to framerate (display's refresh rate).

f is not called when the window is in background by default. This setting is configurable with `SetRunnableInBackground`.

Run returns error when 1) OpenGL error happens, 2) audio error happens or 3) f returns error. In the case of 3), Run returns the same error.

Don't call Run twice or more in one process.

