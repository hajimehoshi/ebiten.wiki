# Now we are moving the articles to https://ebiten.org. Contributions to https://github.com/ebiten/ebiten.org are welcome!

# What is Ebiten?

[Ebiten (海老天)](https://github.com/hajimehoshi/ebiten) is a game library written in Go, and you might be wondering what is "海老天". It's actually shrimp of Tempura (≒ fried shrimp) in Japanese 🍤.

![](http://i.imgur.com/NPbjFJp.png)

Ebiten is a cross-platform library, which means you can run Ebiten on these platforms:

* Desktop: Windows, macOS, Linux, FreeBSD
* Mobile: Android, iOS
* Web browser: Chrome, Firefox, Safari and Edge (powered by GopherJS and WebAssembly)

There're already [some examples available on the website](https://hajimehoshi.github.io/ebiten/#examples), and you can also found the [documentation of Ebiten by clicking here](https://godoc.org/github.com/hajimehoshi/ebiten).

# Get Ebiten package

Before we get started, you would need to `go get` the Ebiten package:

```bash
go get github.com/hajimehoshi/ebiten/...
```

# Write your first game with Ebiten

Once you got the Ebiten package, you can start to write your own game with Ebiten!

## Import Ebiten

We'll use Ebiten in our program, so the first thing is to `import` the Ebiten package which we `go get`-ed before, so put this code at the top of your program.

```go
package main

import (
    "github.com/hajimehoshi/ebiten"
    "github.com/hajimehoshi/ebiten/ebitenutil" // This is required to draw debug texts.
)
```

## Screen update and display

To display a text, we can use `ebitenutil.DebugPrint(image, text)`, which is a function for displaying a debug information, but we can also use it to display a text.

```go
func update(screen *ebiten.Image) error {
    ebitenutil.DebugPrint(screen, "Our first game in Ebiten!")
    return nil
}
```

`screen *ebiten.Image` is the main canvas in Ebiten (you can think it as the main layer of the screen), and we are going to use `ebitenutil.DebugPrint` to print a `Our first game in Ebiten!` text on our screen.

But hey! It's not done yet, because you'll need to tell Ebiten to run your `update()` function per frame.

## Initialize Ebiten

It's time to configure Ebiten through `ebiten.Run(update, width, height, scale, title)`. This tells which function to loop, the size of the window, and what title of our game is.

* `update` is the parameter that you would need to pass a function which will always be called at the each of the frame. We will pass our `update()` function though here.
* `width` and `height` are the width and the height of the game window.
* `scale` is the value that will scale your game window, for example if you set it as `2` and draw a `16x16` canvas on the screen it'll be rendered as 32x32 (twice larger).
* `title` is the title of the game window.

Let's write the following code in your `main()` function!

```go
func main() {
    if err := ebiten.Run(update, 320, 240, 2, "Hello world!"); err != nil {
        panic(err)
    }
}
```

This will generate a 320x240 game window and it will be scaled twice larger (so it's actually a 640x480 window), and the window will be titled as `Hello world!`.

# Review

Here's the fully example:

```go
package main

import (
    "github.com/hajimehoshi/ebiten"
    "github.com/hajimehoshi/ebiten/ebitenutil"
)

func update(screen *ebiten.Image) error {
    ebitenutil.DebugPrint(screen, "Our first game in Ebiten!")
    return nil
}

func main() {
    if err := ebiten.Run(update, 320, 240, 2, "Hello world!"); err != nil {
        panic(err)
    }
}
```

# Run

Your first game with Ebiten written in Go is quietly done! Now execute it though the following command in your terminal.

```bash
go run ./main.go
```

And you can see the result.

![](http://i.imgur.com/53c2pJ6.png)