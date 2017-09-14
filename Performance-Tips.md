# Make similar draw function calls successive

The less draw commands, the better the performance is.

One drawing function like `DrawImage` or `Fill` is usually treated as one (internal) draw command, but there is an exception. Drawing commands for one image are treated as one draw command when all the below conditions are satisfied:

* All the functions are `DrawImage`
* All the render sources are same (`B` in `A.DrawImage(B, op)`) and not changed (no drawing commands for B).
* All the color matrices are same
* All the composite modes are same

examples/sprites is a good example to draw > 10000 sprites with one draw command.

All drawing commands for one image are not needed to be successive for merging. For example, let's consider the below code:

```go
A.DrawImage(B, op1)
// ...
C.DrawImage(D, op2)
// ...
A.DrawImage(B, op3)
```

In the code, the first command and the third command can be merged. If the image B is changed between the two commands, the commands are not merged.

# Avoid changing render sources' pixels

Ebiten records almost all draw functions in order to restore when context lost happens. When a render source's pixel is changed after it is used as a render source, Ebiten tries a complicated calculation for restoring.

```
A.DrawImage(B, op) // B is a render source
B.DrawImage(C, op) // tries to change B's pixels. Avoid this if possible.
```

As well, cyclic drawing should also be avoided.

```
A.DrawImage(B, op)
B.DrawImage(A, op) // cyclic drawing! Avoid this if possible.
```

# Avoid using the screen as a render source

The screen is a special image because the image is cleared at every frame. As explained above, Ebiten records a drawing function calls but using the screen  as a render source makes the calculation complicated.

# Don't call (*Image).ReplacePixels too much

ReplacePixels is a relatively heavy function that calls `glTexSubImage2D` internally.

# Don't call (*Image).At too much

At is also heavy that tries to solve all the queued draw commands.
