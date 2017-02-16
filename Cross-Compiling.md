You may not have a Windows or Linux machine handy.
But thanks to xgo, it is possible to cross-compile games made with ebiten!

You will need xgo:  
```go get github.com/karalabe/xgo```

You will also need Docker:  
https://www.docker.com/products/overview  
Make sure docker is in your PATH.

Make sure your ebiten game is in your GOPATH and run this to cross-compile your game to windows:  
```xgo --targets=windows/* /path/to/ebiten/game/in/gopath```

NOTE: make sure you have a couple of GB's space as xgo will download what it needs to cross-compile the game.

To cross compile for linux, run:  
```xgo --targets=linux/* /path/to/ebiten/game/in/gopath```