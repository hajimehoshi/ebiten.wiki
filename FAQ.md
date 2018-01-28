# General

## `go run` is too slow

You can install Ebiten library with the below command so that you can avoid compiling Ebiten each time when compiling your game.

```shell
go install github.com/hajimehoshi/ebiten/...
```

As of Go 1.10, build cache system is changed and you might not need the above tips.

## Why do the examples use the build tag `example`?

With the build tag, `go get -u github.com/hajimehoshi/ebiten/...` doesn't install the example binaries in your `$GOPATH/bin`.

Such build tags are an idiom you can find e.g. in `golang.org/x/exp/shiny/example`.

## My app built with Ebiten creates an unknown process `Console Window Host`. What is this?

This is because your app is still a console app, not a GUI app. Ebiten tries to close the console when necessary, but the app itself is still not recognized as a GUI app. You can suppress this by specifying ldflags when go-building like this:

```
go build -ldflags -H=windowsgui path/to/your/game
```

## Why did you name the lib 'Ebiten'?

It's because Ebiten is delicious.

# Graphics

## How to draw lines?

Use [`ebitenutil.DrawLine`](http://godoc.org/github.com/hajimehoshi/ebiten/ebitenutil#DrawLine). Note that this function is only for debugging and prototyping only.

See [the discussion #137](https://github.com/hajimehoshi/ebiten/issues/137) on other primitive drawings.

## How to take a screenshot?

As a `ebiten.Image` is just a standard `image.Image`, you can pass it to, e.g. `png.Encode`.

```go
func update(screen *ebiten.Image) error {
        // update logic

        // render to the screen

        if needsToTakeScreenshot {
                f, err := os.Create("screen.png")
                defer f.Close()
                if err != nil {
                        return err
                }
                if err := png.Encode(f, screen); err != nil {
                        return err
                }
        }
        return nil
}
```

## Ebiten's screen is scaled (and blurred) on high-DPI screen. Can I disable this scaling? In other words, can I have a high-DPI mode?

You can pass `1 / ebiten.DeviceScaleFactor()` to `Run`'s scale argument so that you can get the screen without scaling by the device scale. For an actual example, see [examples/highdpi](https://github.com/hajimehoshi/ebiten/blob/master/examples/highdpi/main.go).