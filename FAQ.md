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