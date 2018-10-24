# Prerequisites (Desktop)

On desktops, Ebiten uses `github.com/go-gl/glfw` and as such requires some setup to use OpenGL. See [Installation Steps](https://github.com/go-gl/glfw/blob/master/README.md#installation) for `go-gl/glfw`.

# Install

Let's get the Ebiten source code and compile it.

```sh
go get github.com/hajimehoshi/ebiten/...
```

If you want to run your game on a web browser, execute this:

```sh
go get github.com/gopherjs/gopherjs
go get github.com/gopherjs/gopherwasm/js
```

If you don't want to recompile every time when you run your game, you can install them.

```sh
go install github.com/hajimehoshi/ebiten/...
```

# Modules (Go 1.11 and later)

As of Go 1.11, modules are introduced. You can work with Ebiten without GOPATH environment variable. If you want to use Ebiten with modules, execute these commands with Go 1.11:

```sh
# Write your game at your favorite directory.
cd yourgame
# ...

# Initialize go.mod by `go mod`.
# Use URL for your package like `github.com/yourname/yourgame`.
# If you are not sure and don't plan to share it so far, `example.com/m` is fine.
go mod init example.com/m

# Run your game.
# `go run` installs related libraries automatically.
go run .
```
