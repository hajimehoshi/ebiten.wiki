[PocketCHIP](https://getchip.com/pages/pocketchip) is a very small Linux machine with display and keyboard mainly for developing and playing 8bit-like games. As this is just a Linux machine, Ebiten should work on CHIP. Write games in Go and enjoy it on cool devices!

# Install Go

Unfortunately, Go available from `apt-get` is too old. CHIP's architecture is ARM v7 (you can check `uname -m` on the terminal), thus you can use Go [Linux/ARMv6 binary](https://golang.org/dl/). Let's download the newest one (Ebiten works on Go 1.7 or newer).

# Install dependencies

Besides `git` and `gcc`, let's install dependencies. See [[Ebiten installation document on Linux]].

# Install Ebiten

`go get -u github.com/hajimehoshi/ebiten/...`

It takes about 5 minutes or so. Please be patient.

(TBD)