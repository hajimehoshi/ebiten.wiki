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

# Modules (Go 1.11 beta 2)

As of Go 1.11, modules are introduced experimentally. You can work with Ebiten without GOPATH environment variable. If you want to use Ebiten with modules, execute these commands with Go 1.11 beta 2:

```
# Create your workspace
mkdir mygo
cd mygo
go1.11beta2 mod -init -module example.com/m
#   The above module name is arbitrary.
#   If you want to make this public on GitHub later,
#   name it properly like github.com/yourname/yourgame.

# Get the latest Ebiten (This is optional:
# If you skip this, the latest stable version will be used.)
go1.11beta2 get github.com/hajimehoshi/ebiten@master

# Write your game
editor main.go

# Run your game
go1.11beta2 run .
```
