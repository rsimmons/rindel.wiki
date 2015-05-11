### Simple Animation Expression
Fran paper example. an expression defining a simple animation. "the following expression evaluates to an animation containing a circle over a square". "bigger" is drawing-scaling function, "over" is a function that layers drawings to form a new drawing.

Haskell/Fran (from paper):

```
bigger (sin time) circle `over` bigger (cos time) square
```

Our implementation. The only difference is our function-invocation syntax is "C-style":

```
over(bigger(sin(time), circle), bigger(cos(time), square))
```

### Simple State Machine

A simple state machine that switches its output value on each input event. "a color-valued behavior that changes cyclically from red to green with each button press".

Haskell/Fran (from paper):

```
colorCycle t0 =
  red `untilB` lbp t0 *=> \t1 ->
  green `untilB` lbp t1 *=> \t2 ->
  colorCycle t2
```

Our "flat" implementation:

```
colorCycle = proc(lbp) {
  greenState = proc {
    on lbp become redState()
    yield green
  }
  redState = proc {
    on lbp become greenState()
    yield red
  }
  yield redState()
}
```

Our "nested" implementation, corresponding more closely to Fran version:

```
colorCycle = proc(lbp) {
  yield red
  on lbp become proc {
    yield green
    on lbp become colorCycle(lbp)
  }() // need these parens, ala an IIFE
}
```

### Counting Events

Count events in input stream. Output is integer step stream:

```
eventCount = proc(events) {
  countFrom = proc(count) {
    on events become countFrom(count+1)
    yield count
  }
  yield countFrom(0)
}
```

### Bouncing Particle in 1d

Points argument is "integration points" event stream, the points in time at which we sample the integrand and update integral value.

Haskell/Fran implementation (from paper):
```
bounce minVal maxVal y0 v0 g t0 = path
  where path = start t0 (y0, v0)
        start t0 (y0, v0) = y `untilB` doBounce +=> start
        where y = lift0 y0 + integral v t0
              v = lift0 v0 + integral g t0
              reciprocity = 0.8
              doBounce :: Event (RealVal, RealVal) — returns new y and v
              doBounce = (collide `snapshot` pairB y v) ==> snd ==> \ (yHit, vHit) ->
                         (yHit, -reciprocity * vHit)
              collide = predicate (y <=* lift0 minVal &&* v<=*0 ||*
                                   y >=* lift0 maxVal &&* v>=*0) t0
```

Our implementation:
```
bounce = proc(minVal, maxVal, y0, v0, g, points) {
  start = proc(y0, v0) {
    y = y0 + integral(v, points)
    v = v0 + integral(g, points)
    reciprocity = 0.8
    collision = (y <= minVal && v <= 0) || (y >= maxVal && v >= 0) // bool step stream

    // we assume "on ... become ..." syntax where condition can be bool stream, not just events
    // TODO: decide about "sample" thing here. special syntax, e.g. "@"? automatically sample?
    on collision become start(sample(y), -reciprocity*sample(v))

    yield y
  }
  yield start(y0, v0)
}
```