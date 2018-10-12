This cheat sheet describes the essential APIs that are commonly used. For the complete list of the API, see the [GoDoc](https://godoc.org/github.com/hajimehoshi/ebiten).

# Table of Contents

* [General](#general)
  * [`ebiten.Run`](#ebitenrun)
  * [`ebiten.IsDrawingSkipped`](#ebitenisdrawingskipped)
  * [`ebitenutil.DebugPrint`](#ebitenutildebugprint)
* [Graphics](#graphics)
  * [`ebiten.Image`](#ebitenimage)
    * [`ebiten.NewImage`](#ebitennewimage)
    * [`ebiten.NewImageFromImage`](#ebitennewimagefromimage)
    * [`(*ebiten.Image).Clear`](#ebitenimageclear)
    * [`(*ebiten.Image).Fill`](#ebitenimagefill)
    * [`(*ebiten.Image).Size`](#ebitenimagesize)
    * [`(*ebiten.Image).DrawImage`](#ebitenimagedrawimage)
  * [`ebiten.DrawImageOptions`](#ebitendrawimageoptions)
  * [`ebiten.Filter`](#ebitenfilter)
  * [`ebiten.GeoM`](#ebitengeom)
    * [`(*ebiten.GeoM).Translate`](#ebitengeomtranslate)
    * [`(*ebiten.GeoM).Scale`](#ebitengeomscale)
    * [`(*ebiten.GeoM).Rotate`](#ebitengeomrotate)
  * [`ebiten.ColorM`](#ebitencolorm)
    * [`(*ebiten.ColorM).Scale`](#ebitencolormscale)
    * [`(*ebiten.ColorM).Translate`](#ebitencolormtranslate)
    * [`(*ebiten.ColorM).ChangeHSV`](#ebitencolormchangehsv)
* [Input](#input)
  * [`ebiten.IsKeyPressed`](#ebiteniskeypressed)
  * [`inpututil.IsKeyJustPressed`](#inpututiliskeyjustpressed)
  * [`ebiten.Key`](#ebitenkey)
  * [`ebiten.CursorPosition`](#ebitencursorposition)
  * [`ebiten.IsMouseButtonPressed`](#ebitenismousebuttonpressed)
  * [`inpututil.IsMouseButtonJustPressed`](#inpututilismousebuttonjustpressed)
  * [`ebiten.MouseButton`](#ebitenmousebutton)

# General

## `ebiten.Run`

```go
func Run(f func(*Image) error, width, height int, scale float64, title string) error
```

`Run` runs the game. `f` is a function which is called at every frame. The argument `(*Image)` is the render target that represents the screen. The screen size is based on the given values (`width` and `height`).

Ebiten tries to call f 60 times a second. In other words, TPS (ticks per second) is 60. This is not related to framerate (display's refresh rate).

f is not called when the window is in background by default. This setting is configurable with `SetRunnableInBackground`.

`Run` returns error when 1) OpenGL error happens, 2) audio error happens or 3) f returns error. In the case of 3), `Run` returns the same error.

Don't call Run twice or more in one process.

## `ebiten.IsDrawingSkipped`

```go
func IsDrawingSkipped() bool
```

`IsDrawingSkipped` returns true if rendering result is not adopted. It is recommended to skip drawing images or screen when `IsDrawingSkipped` is true.

The typical code with `IsDrawingSkipped` is this:

```go
func update(screen *ebiten.Image) error {

    // Update the state.

    // When IsDrawingSkipped is true, the rendered result is not adopted.
    // Skip rendering then.
    if ebiten.IsDrawingSkipped() {
        return nil
    }

    // Draw something to the screen.

    return nil
}
```

## `ebitenutil.DebugPrint`

```go
func DebugPrint(image *ebiten.Image, str string) error
```

(Defined at [`ebitenutil` package](https://godoc.org/github.com/hajimehoshi/ebiten/ebitenutil))

DebugPrint draws the string str on the image on left top corner.

DebugPrint always returns nil.

# Graphics

## `ebiten.Image`

```go
type Image struct {
    // contains filtered or unexported fields
}
```

`Image` represents a rectangle set of pixels. The pixel format is alpha-premultiplied RGBA. `Image` implements [`image.Image`](https://golang.org/pkg/image/#Image).

### `ebiten.NewImage`

```go
func NewImage(width, height int, filter Filter) (*Image, error)
```

`NewImage` returns an empty image. `NewImage` always returns nil error (so you can ignore that).

`filter` argument is just for backward compatibility. If you are not sure, specify `FilterDefault`.

### `ebiten.NewImageFromImage`

```go
func NewImageFromImage(source image.Image, filter Filter) (*Image, error)
```

`NewImageFromImage` creates a new image with the given image (source). `NewImageFromImage` always returns nil error.

`filter` argument is just for backward compatibility. If you are not sure, specify `FilterDefault`.

### `(*ebiten.Image).Clear`

```go
func (i *Image) Clear() error
```

`Clear` resets the pixels of the image into 0.

`Clear` always returns nil.

### `(*ebiten.Image).Fill`

```go
func (i *Image) Fill(clr color.Color) error
```

`Fill` fills the image with a solid color.

`Fill` always returns nil.

### `(*ebiten.Image).Size`

```go
func (i *Image) Size() (width, height int)
```

`Size` returns the size of the image.

### `(*ebiten.Image).DrawImage`

```go
func (i *Image) DrawImage(img *Image, options *DrawImageOptions) error
```

`DrawImage` draws the given image on the image `i`.

`DrawImage` accepts the `options`. For details, see the document of `DrawImageOptions`.

`DrawImage` determines the part to draw, then `DrawImage` applies the geometry matrix and the color matrix.

For drawing, the pixels of the argument image at the time of this call is adopted. Even if the argument image is mutated after this call, the drawing result is never affected.

When the given image is as same as `i`, DrawImage panics.

`DrawImage` works more efficiently as batches when the successive calls of DrawImages satisfies the below conditions:

* All render targets are same (`A` in `A.DrawImage(B, op)`)
* All render sources are same (`B` in `A.DrawImage(B, op)`)
  * This is not a strong request since different images might share a same inner
    OpenGL texture in high possibility. This is not 100%, so using the same render
    source is safer.
* All ColorM values are same, or all the ColorM have only 'scale' operations
* All CompositeMode values are same
* All Filter values are same

For more performance tips, see [[Performance Tips]].

`DrawImage` always returns nil.

## `ebiten.DrawImageOptions`

```go
type DrawImageOptions struct {
    // SourceRect is the region of the source image to draw.
    // If SourceRect is nil, whole image is used.
    SourceRect *image.Rectangle

    // GeoM is a geometry matrix to draw.
    // The default (zero) value is identify, which draws the image at (0, 0).
    GeoM GeoM

    // ColorM is a color matrix to draw.
    // The default (zero) value is identity, which doesn't change any color.
    ColorM ColorM

    // CompositeMode is a composite mode to draw.
    // The default (zero) value is regular alpha blending.
    CompositeMode CompositeMode

    // Filter is a type of texture filter.
    // The default (zero) value is FilterDefault.
    Filter Filter
}
```

`DrawImageOptions` represents options to render an image on an image.

## `ebiten.Filter`

```go
type Filter int
```

Filter represents the type of texture filter to be used when an image is maginified or minified.

```go
const (
    // FilterDefault represents the default filter.
    FilterDefault Filter = Filter(graphics.FilterDefault)

    // FilterNearest represents nearest (crisp-edged) filter
    FilterNearest Filter = Filter(graphics.FilterNearest)

    // FilterLinear represents linear filter
    FilterLinear Filter = Filter(graphics.FilterLinear)
)
```

## `ebiten.GeoM`

```go
type GeoM struct {
    // contains filtered or unexported fields
}
```

`GeoM` represents a matrix to transform geometry when rendering an image.

The initial value is identity.

### `(*ebiten.GeoM).Translate`

```go
func (g *GeoM) Translate(tx, ty float64)
```

`Translate` translates the matrix by (`tx`, `ty`).

### `(*ebiten.GeoM).Scale`

```go
func (g *GeoM) Scale(x, y float64)
```

`Scale` scales the matrix by (`x`, `y`).

### `(*ebiten.GeoM).Rotate`

```go
func (g *GeoM) Rotate(theta float64)
```

`Rotate` rotates the matrix by `theta`. The unit is radian.

## `ebiten.ColorM`

```go
type ColorM struct {
    // contains filtered or unexported fields
}
```

`ColorM` represents a matrix to transform coloring when rendering an image.

`ColorM` is applied to the straight alpha color while an Image's pixels' format is alpha premultiplied. Before applying a matrix, a color is un-multiplied, and after applying the matrix, the color is multiplied again.

The initial value is identity.

### `(*ebiten.ColorM).Scale`

```go
func (c *ColorM) Scale(r, g, b, a float64)
```

`Scale` scales the matrix by (`r`, `g`, `b`, `a`).

### `(*ebiten.ColorM).Translate`

```go
func (c *ColorM) Translate(r, g, b, a float64)
```

`Translate` translates the matrix by (`r`, `g`, `b`, `a`).

### `(*ebiten.ColorM).ChangeHSV`

```go
func (c *ColorM) ChangeHSV(hueTheta float64, saturationScale float64, valueScale float64)
```

`ChangeHSV` changes HSV (Hue-Saturation-Value) values. `hueTheta` is a radian value to rotate hue. `saturationScale` is a value to scale saturation. `valueScale` is a value to scale value (a.k.a. brightness).

# Input

## `ebiten.IsKeyPressed`

```go
func IsKeyPressed(key Key) bool
```

`IsKeyPressed` returns a boolean indicating whether `key` is pressed.

## `inpututil.IsKeyJustPressed`

```go
func IsKeyJustPressed(key ebiten.Key) bool
```

(Defined at [`inpututil` package](https://godoc.org/github.com/hajimehoshi/ebiten/inpututil))

`IsKeyJustPressed` returns a boolean value indicating whether the given `key` is pressed just in the current frame.

## `ebiten.Key`

```go
type Key int
```

Key represents a keyboard key. These keys represent pysical keys of US keyboard. For example, KeyQ represents Q key on US keyboards and ' (quote) key on Dvorak keyboards.

```go
const (
    Key0            Key = Key(input.Key0)
    Key1            Key = Key(input.Key1)
    Key2            Key = Key(input.Key2)
    Key3            Key = Key(input.Key3)
    Key4            Key = Key(input.Key4)
    Key5            Key = Key(input.Key5)
    Key6            Key = Key(input.Key6)
    Key7            Key = Key(input.Key7)
    Key8            Key = Key(input.Key8)
    Key9            Key = Key(input.Key9)
    KeyA            Key = Key(input.KeyA)
    KeyB            Key = Key(input.KeyB)
    KeyC            Key = Key(input.KeyC)
    KeyD            Key = Key(input.KeyD)
    KeyE            Key = Key(input.KeyE)
    KeyF            Key = Key(input.KeyF)
    KeyG            Key = Key(input.KeyG)
    KeyH            Key = Key(input.KeyH)
    KeyI            Key = Key(input.KeyI)
    KeyJ            Key = Key(input.KeyJ)
    KeyK            Key = Key(input.KeyK)
    KeyL            Key = Key(input.KeyL)
    KeyM            Key = Key(input.KeyM)
    KeyN            Key = Key(input.KeyN)
    KeyO            Key = Key(input.KeyO)
    KeyP            Key = Key(input.KeyP)
    KeyQ            Key = Key(input.KeyQ)
    KeyR            Key = Key(input.KeyR)
    KeyS            Key = Key(input.KeyS)
    KeyT            Key = Key(input.KeyT)
    KeyU            Key = Key(input.KeyU)
    KeyV            Key = Key(input.KeyV)
    KeyW            Key = Key(input.KeyW)
    KeyX            Key = Key(input.KeyX)
    KeyY            Key = Key(input.KeyY)
    KeyZ            Key = Key(input.KeyZ)
    KeyAlt          Key = Key(input.KeyAlt)
    KeyApostrophe   Key = Key(input.KeyApostrophe)
    KeyBackslash    Key = Key(input.KeyBackslash)
    KeyBackspace    Key = Key(input.KeyBackspace)
    KeyCapsLock     Key = Key(input.KeyCapsLock)
    KeyComma        Key = Key(input.KeyComma)
    KeyControl      Key = Key(input.KeyControl)
    KeyDelete       Key = Key(input.KeyDelete)
    KeyDown         Key = Key(input.KeyDown)
    KeyEnd          Key = Key(input.KeyEnd)
    KeyEnter        Key = Key(input.KeyEnter)
    KeyEqual        Key = Key(input.KeyEqual)
    KeyEscape       Key = Key(input.KeyEscape)
    KeyF1           Key = Key(input.KeyF1)
    KeyF2           Key = Key(input.KeyF2)
    KeyF3           Key = Key(input.KeyF3)
    KeyF4           Key = Key(input.KeyF4)
    KeyF5           Key = Key(input.KeyF5)
    KeyF6           Key = Key(input.KeyF6)
    KeyF7           Key = Key(input.KeyF7)
    KeyF8           Key = Key(input.KeyF8)
    KeyF9           Key = Key(input.KeyF9)
    KeyF10          Key = Key(input.KeyF10)
    KeyF11          Key = Key(input.KeyF11)
    KeyF12          Key = Key(input.KeyF12)
    KeyGraveAccent  Key = Key(input.KeyGraveAccent)
    KeyHome         Key = Key(input.KeyHome)
    KeyInsert       Key = Key(input.KeyInsert)
    KeyLeft         Key = Key(input.KeyLeft)
    KeyLeftBracket  Key = Key(input.KeyLeftBracket)
    KeyMenu         Key = Key(input.KeyMenu)
    KeyMinus        Key = Key(input.KeyMinus)
    KeyNumLock      Key = Key(input.KeyNumLock)
    KeyPageDown     Key = Key(input.KeyPageDown)
    KeyPageUp       Key = Key(input.KeyPageUp)
    KeyPause        Key = Key(input.KeyPause)
    KeyPeriod       Key = Key(input.KeyPeriod)
    KeyPrintScreen  Key = Key(input.KeyPrintScreen)
    KeyRight        Key = Key(input.KeyRight)
    KeyRightBracket Key = Key(input.KeyRightBracket)
    KeyScrollLock   Key = Key(input.KeyScrollLock)
    KeySemicolon    Key = Key(input.KeySemicolon)
    KeyShift        Key = Key(input.KeyShift)
    KeySlash        Key = Key(input.KeySlash)
    KeySpace        Key = Key(input.KeySpace)
    KeyTab          Key = Key(input.KeyTab)
    KeyUp           Key = Key(input.KeyUp)
)
```

## `ebiten.CursorPosition`

```go
func CursorPosition() (x, y int)
```

`CursorPosition` returns a position of a mouse cursor.

## `ebiten.IsMouseButtonPressed`

```go
func IsMouseButtonPressed(mouseButton MouseButton) bool
```

`IsMouseButtonPressed` returns a boolean indicating whether `mouseButton` is pressed.

## `inpututil.IsMouseButtonJustPressed`

```go
func IsMouseButtonJustPressed(button ebiten.MouseButton) bool
```

(Defined at [`inpututil` package](https://godoc.org/github.com/hajimehoshi/ebiten/inpututil))

`IsMouseButtonJustPressed` returns a boolean value indicating whether the given mouse button is pressed just in the current frame.

## `ebiten.MouseButton`

```go
type MouseButton int
```

MouseButton represents a mouse button.

```go
const (
    MouseButtonLeft   MouseButton = MouseButton(input.MouseButtonLeft)
    MouseButtonRight  MouseButton = MouseButton(input.MouseButtonRight)
    MouseButtonMiddle MouseButton = MouseButton(input.MouseButtonMiddle)
)
```

