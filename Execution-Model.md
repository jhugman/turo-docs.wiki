Turo's execution model is order-independent.

This is to say that a `turo` document's evaluation order is not determined by the order in which the statements appear.

Turo statements can be definition statements where one or more identifiers are defined. These identifiers will be useful in other parts of the document.

e.g. some definition statements that define some identifiers.
```
x = 1
unit player players : Population
unit team teams = 11 player
square(x) = x^2
```

e.g. statements using the identifiers defined above.
```
10 teams in players
```

Definitions specify a _relationship_ between the identifier and a its value. The value of a given identifier is thus the _current value_ which may change when the identifiers used to define it change.

For example, consider the following:
```
y = x + 1
x = 3
```

Since `y` cannot be calculated without `x`, turo calculates `x` then `y`.

Changing the value of `x`, either by changing the original definition of `x`, or adding a definition of `x` below the original will cause `y` to be re-computed.

When discussing variable assignment, it might be fair to talk about if turo variable assignment is immutable or not.

Given that variables are defined in terms of the current values of other variable, variable assignment may be thought of as an immutable function of other variables.

Cycles of definitions are not tolerated.

e.g. simple cycle
```
a = b
b = a + 1
```

e.g. more complicated
```
a = b
b = c + 1
c = a + 1
```

Changing definitions
--------------------
Turo's primary target is interactive editors. 

The same identifier can be defined multiple times in the same scope however only the final version of the definition is used in the rest of the document.

Previous versions of the definition are deemed 'obsolete'.

Using the same example as above for variable assignment, 
```
y = x + 1
x = 3
x = 5
```
The value of `x` used to calculate `y` is taken from the final definition of `x`, i.e. `x = 5`.

For editors, the document should provide a minimal change set when calling `doc.evaluateStatement`.

For editors where the current value of each statement is continually displayed, obsolete definitions will still update, but their values will not propagate to other statements.

For some editors, the UI is unsuited to editing existing statements e.g. REPL.

For these editors, this is the only way of changing the value of a variable.

For whole document evaluators e.g. command line tools, turo-as-a-service APIs, the obsolete definitions are ignored entirely.

Importing other documents
-------------------------
It is possible to import identifiers from other documents, using the `import` statement.

For example if we have two documents, `foo` and `bar`:

```
// foo.turo
c = 2.998e8 m/s
```

```
// bar.turo
import "foo"
mass = 1 kg
E = mass * c^2
```

The value of `c` used in `bar.turo` is imported from `foo.turo`.

Note that re-defining `c` in `bar.turo` does not change the imported variable `c`, it defines a new one.

e.g.
```
// foo.turo
c = 2.998e8 m/s
cSquared = c^2
```

```
// bar.turo
mass = 1 kg
c = 1 m/s
c^2 == cSquared // false
```

Imported documents can in turn import other documents. 

```
// earth.turo
import "metric"

const g = 9.8655 m/s
const radius = 20000 km
const mass = 100000000 tonnes
```

All identifiers available in the document scope are available to any documents importing them.
```
import "earth"

altitude = 4.5 km
distance_from_core = radius + altitude
```

### Implementers' note
Set `EditableDocument.storage` to where documents come from. 

This is a singleton object that translates the string coming from the import statement into a string to be evaluated.

Once the document string is evaluated, and an `EditableDocument` is cached here. The document will keep upto date as they are edited. (Changes to an imported document do not yet reflect on the document that it imports).

This storage is used in importing documents, but should also be finding documents to edit.

Scopes
======
The document scope is a special case of all scopes.

All identifier referencing conform to the scope lookup/search rules. 

Scopes provide a valuable component to build on when designing and building new features, especially if those features are combinable.

The implicit top-level scope of the document is called the document scope.

Many new features of turo will defining some kind of scope. 

Functions, for example, may have an implicit or explicit block scope, e.g.:

```
squared(x) = x^2

hypotenuse(adj, opp) = (
  sum = adj^2 + opp^2
  sqrt sum
)
```

The scope in which `hypotenuse` is defined is said to be the parent scope of the block scope used to define it, i.e. the document scope.

A scope has access to all identifiers that its parent can access. A variable defined in a child scope does not change a variable of the same name in its parent scope.

```
density = 1 g/cm^3
volume = 2 m^3
sphereMass(radius) = (
  volume = 4/3 * pi * radius^3
  mass * volume
)
volume // is still in this scope 2 m^3
mass = sphereMass(1 cm)
```

Imports into a scope are searched for identifiers before the parent scope:
```
pi = 3.1415 // the correct pi
stupid_circumference(radius) = (
  import "wrong_pi"
  pi // 3
  2 * pi * radius
)

pi // the correct pi
stupid_circumference(2m) // 12 m
```

The execution model is designed to allow each scope to be independently executed:
* A function's block should use the same order independence execution model.
* Changing the definition of a function should change the callers of the function.