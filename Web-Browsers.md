See [[Installation]].

Compile your game with [GopherJS](http://www.gopherjs.org/):

```sh
$ gopherjs build -o yourgame.js path/to/yourgame
```

Then, open the below HTML on your HTTP server:

```html
<!DOCTYPE html>
<script src="yourgame.js"></script>
```

NOTE: `file://` URL may not work with Ebiten. Execute your game on a HTTP server.

If you want to embed your game into your web page, using iframe is strongly recommended.

# Restrictions

On both Android and iOS, touching is required to start sound. This is the browser's restriction.

# Emulate context-lost

```
document.getElementsByTagName("canvas")[0].getContext("webgl").getExtension('WEBGL_lose_context').loseContext();
```

Note that Ebiten automatically restores images on desktop browsers when the context is lost. This restoring doesn't work on mobile browsers for a performance reason.

# Run examples on browsers

```
gopherjs serve --tags=example
```

And access to `http://127.0.0.1:8080/github.com/hajimehoshi/ebiten/examples/blocks`.
