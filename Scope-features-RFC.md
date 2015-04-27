For all these examples, my syntax design principles are:
 * a little lispy, but with more punctuation and fewer language features.
 * user defines almost all words
 * prefer to use '(' and ')' where [] or {} would do. 
 * prefer not to use commas as item separator. Acknowledge that some syntaxt collisions may require them.
 * prefer to use '=' as much as possible, deviating when necessary.
 * add complication to the library (re-usable docs imported by the users) authors, not the users.


One of the things I've just built are scopes. This is almost exactly how you'd imagine block or function or document scope to work, but I haven't built any language features that use them yet (the new import statement does).

I've been thinking about:

Functions
---------

```
square(x) = x^2
hypotenuse(x y) = (
  sum = x^2 + y^2
  sqrt sum
)

64 == square(8)      // true
5 == hypotenuse(3 4) // true
```

I don't think there is much to discuss if you accept the notion that functions should be a implemented.
The block scope rules are already defined, such that identifiers defined within the scope don't affect identifiers in the parent scope.

On Dot's suggestion: use '=' instead of '->', I generalized to a syntax design principle.

The statements will be evaluated in whatever order is needed, we just need to know which is the return expression.

If you think not having a 'return' statement is a good idea, there are two simple option and one complicated one and clunky one. Implicit returns annoy some programmers, but turo isn't just for them.

So: just return the first or last statement in the block. I prefer the last.

I can easily see we are going to want function literals. Once we have that anonymous functions are a given.

We might be able to support recursion, which would pretty much make turo Turing Complete, which gives me pause for thought.

I've also been thinking on and off for a long time about what I'm calling:

Statement Pinning
-----------------
The problem here is this: turo updates the statements live, no matter what the statement order, like a spreadsheet.

So how do you capture a value at a particular point, and then continue on, making a change that /doesn't/ update the pinned value/statement?

Tom, you had a different kind of assignment in mind, and perhaps the editor could help writing the pinned value:

```
side = 1 cm
volume = side ^ 3
sugarcube <- circum
side = 50 m
applestore <- circum
```

I don't quite remember the rest of it, although I think the editor had to hold some state.

Thinking about this now scopes and the execution graph is built, I thinking the editor may be able to help us bootstrap (what I think is) a really interesting feature.

I don't think it solves the problem of pinning, but perhaps with your help, it can.

Say we define a calculation
```
side = 1 cm
volume = side ^ 3
sugarcube = volume(side = 1cm)
applestore = volume(side = 50m)
```

The thing within the brackets are not named arguments, but a 'snapshot' of the state needed to calculate the volume.
How is that different to calling a function?

 * a variable definition becomes syntactic sugar for a curryable function definition.
 * the snapshot (I don't like the word) overides variables which would've ordinarily used. In as-a-function terms, named arguments sent to all function callees. Redundant named arguments is (easiest) tolerated.

There's a bunch of things possible. Almost all of them horrible and shouldn't be done. There are several versions of the nice ones I can think of, so squinty eyes and feedback are both required.

```
volume = area * height
  height = 5 m
  area = 2 m^2

cylinder = volume(area = 2 * pi * radius)
  radius = 2 cm

cuboid = volume(area = width ^ 2)
  width = 1 cm

toiletRoll = cylinder(
  radius = 4 cm 
  height = 6 inches
)
```
Note that `height` and `area` are indented. They don't need to be indented and they don't need to be near the `volume` definition. Visually placing them so, and make them feel like default values

I don't quite have a feel of how we combine snapshots as we go down the stack.
```
thickess = 2 cm
totalHeight = 50 cm

height = totalHeight - thickness

stoolLeg = cuboid(
  width = thickness
)

stoolTop = cylinder(
  radius = thickness
)

stool = 4 * stoolLeg + stoolTop

myStool = stool(
  totalHeight = 62 cm
  thickness = 2 inches
  width = 35 cm
)
```

The next bits suprised me. These aren't named arguments, their captured scope.

```
squareStool = (4 * stoolLeg + stoolTop) (
  area = width ^ 2
)
```

Why I like this: 
  * It adds hardly any syntax, so less to implement, and you can leave it up to the user
  * It's not complicated. Editor tools could bootstrap this, easy.
  * It's super powerful, adding a lot of scope for turo program complexity.

Why I don't like this:

  * It doesn't solve pinning! Extra syntax to pin a /value/ rather than a /state/ is needed.

```
x = 5
y = 3 * x + 5
y1 = y [40.0] // now I can go and edit the whole document, not just the terminals.

```
```
y = m * xa + c
  xo = 0
  xa = x - xo
  m = 1
  c = 0

// does it make sense to combine them?
y2 = y (x = 2) [45] -- yes! temporary editing might be useful.
y3 = y (x = c [2]) -- potentially redundant mess. Can't say yet.
```

  * It doesn't replace functions! 
    - It does need extra syntax for function literals (not necessarily a bad thing)
    - It's pretty verbose without lots of extra syntax (grammar as progressive disclosure!)
    - Somethings don't need a default. In fact it makes no real sense to have a default. 
    - Because it's so light on extra syntax, tooling may have reach a limit relatively quickly.

```
squared = x^2
  x = 1
```

  * It doesn't replace functions! It does make editing a document (hopefully) nice, but for importable 'functions' (that may be added to a keyboard), it's worse than useless: it is difficult for tools to know what is intentionally exported 'function' and what is just a default argument. This could be made easier by adding extra syntax to exported symbols: 

```
operator x squared = x^2

const GOOG = 100 USD / share

operator n C r = 
  n! / (n - r)!

const g = 9.80665 m/s^2

var BMI = weight kg / (height m)^2
  height = 1 m
  weight = 1 kg

// usages in another file
8 squared == 64

leagueMatches = 32 C 2 * 2

myBmi = BMI (
  height = 6 feet
  weight = 80 kg
)

// height is not defined here.

```

A concern about tooling: while the tooling that can be written relatively cheaply, they may steer the user too far down one path.

Asychronous functions
---------------------
This would be fairly straightforward to implement. There is plenty of space in the model for such things to go.

I can think of two examples right now: prompt() and location(). FFI(string) might also count but a foreign function interface would be a path to hell.

You wouldn't write them async of course
```
myLocation = location()
homeLocation = location('Brighton, UK')

// assume we have a lat long type.
distance = myLocation - homeLocation
```

CAS Integration
---------------
Ultimately, there is definitely scope to write a Computer Algebra System here. 

I would /most/ like to calculate roots to find, to find a set of values such that an arbitrary set of (in)equalities are true. This is related to, but nothing like constraint satisfaction :)

```
system circle (radius m) = (
  circumference = 2 * pi * radius
  area = pi * radius ^ 2
  diameter = 2 * radius
)

pipe = circle diameter (area = 5 cm^2)
```

The best I've come across is relatively Coffeequate. The intersection of 'great CAS libraries' and 'written in Javascript' is an empty set.

http://matthewja.com/Coffeequate/

I think it would be a fun little project to poke at Coffeequate and see if it we could persuade turo AST to generate a CQ model. I don't really know if CQ is up to the job.

The first step is essentially thinking up a bunch of examples and trying to code them up in CQ. I have some examples that I'd like to see possible.