# Language features

## Comments
```javascript
// This is a comment.
```

## Variable declarations
```javascript
let x = 1;
let s: str = "a";
const y = 2;
```

## Blocks
```javascript
let x = {
    let y = 2;
    // Omit the semicolon to return a value from the block.
    y + 3
};
```

## Control flow
```javascript
if condition {
    ...
} else {
    ...
}

// Values can be returned
let x = if condition { "a" } else { "b" };

while condition {
    ...
}

for value in iterable {
    ...
}

// Loops support the "break" and "continue" statements.
```

## Scopes
```javascript
let x = 1;
// Create a new scope. Variables can be shadowed.
scope {
    let x = 2;
    let y = 3;
}

// Prints 1
print(x);
// Causes an error - "y" is not defined.
print(y);
```

## Iterables
### Ranges
```javascript
// Create and iterate over a range from 0 (inclusive) to 10 (exclusive).
for i in 0..10 {
    ...
}
```
### Generators
```javascript
// Generators are implemented as pairs of lambdas.
// The first one returns the next value.
// The second one checks if a value is available.

```

## Functions
```javascript
fn add(a: num, b: num) -> num {
    return a + b;
}

// The return statement can be omitted.
// Also, types are now inferred and the function is generic.
fn sub(a, b) {
    a - b
}

// This function takes value references. It can mutate them, and potentially expensive copies are avoided.
fn mul(&a, &b) {
    a * b
}
```

### Lambdas
```javascript
let add = |a: num, b: num| -> num { a + b };

// Brackets can be omitted in lambdas with only a single statement.
let sub = |a, b| a + b;

let mul = |&a, &b| a * b;

let x = 1;
// This lambda captures a variable by value.
let div = |y|[x] y / x;

// This lambda owns a value. With every call, the returned value is increased by one.
let count = ||[i = 0] { i += 1; i };

let j = 0;
// This lambda captures a variable by reference.
let count_2 = ||[&j] { j += 1; j };
```

## Macros
```javascript
// Imports a file. To use the standard library, add an "std:" prefix - for example "std:math"
#import("library.mu");
#import("std:math");
```

## Structures
```javascript
struct Base {
    let x: num;
    let y: num;

    static let NUMBER = 3;

    static fn new(n: num) -> Base {
        Base(n, n)
    }

    fn sum() -> num {
        // Instance members are accessed using the "." operator.
        self.x + self.y
    }

    static fn get_number() -> num {
        // Static members are accessed using the "::" operator.
        Base::NUMBER
    }
}

// Construct an instance.
let base_instance = Base(1, 2);

// Inherits from structure "Base".
struct Child : Base {
    let z: num;
    
    // Methods can be overriden
    fn add() -> num {
        self.x * self.y * self.z
    }
}

// Construct an instance of the child struct.
// Requires values for the base constructor.
let child_instance = Child(1, 2, 3);

// Wraps a number.
struct MyNumber of num {
    fn add(n: num) -> MyNumber {
        // Has the same operations as a number.
        MyNumber(self + n)
    }
}

let wrapped_num = MyNumber(3);

// Wraps a generic type.
struct GenericWrapper of ? {
    fn print() {
        print(self);
    }
}

// Can wrap any type.
let wrapped_generic = GenericWrapper((1, 2, "a"));
```

## Enums
```javascript
enum Direction {
    UP, DOWN, LEFT, RIGHT
}

// Finds the number of options in the enum.
// Prints "4";
print(Direction::_len);

let dir = Direction::LEFT;

// Uses a lookup table to find the name of the option.
// Prints "LEFT".
print(dir.name);

// Finds the value of the option.
// Prints "2".
print(dir.value);

// Enums can be constructed from numbers.
// Warning: this is unchecked, name lookup with an invalid value will cause undefined behavior!
dir = Direction(1);
```

## Tuples
```javascript
// Creates a simple tuple.
let tup = (1, 2, 3);

// Tuple comprehension, applies an operation on every element and creates a new tuple.
let squared = (n * n for n in tup);

// Tuple unpacking.
let a, b, c = tup;

fn func(x, y, z) {
    ...
}
// Tuple unpacking into function call.
func(tup...);

// Homogeneous tuples can be indexed at runtime using a jump table.
let idx = 0;
tup[idx] = 3;
print(tup[idx]);
```

## Memory cell access
```javascript
let cell = ExternBlock::cell1;

cell[10] = 1;
// Large structures can be serialized.
cell[12] = (1, (2, 3));

// The required type has to be specified.
let tup_1: (num, (num, num)) = cell[12];
// Type casts also work.
let tup_2 = cell[12] as (num, (num, num));
```

# Value types

## `num`
A number, supports arithmetic operations.

## `str`
A string.

## tuple
Written as `(type, ...)` - for example `(num, num, (str, str))`.  
Homogeneous tuples can be written as `[count]type` - for example `[3]num` - same as `(num, num, num)`.  
Operators can be used between two tuples or a tuple and a scalar value.
- `(1, 2) + (3, 4)` -> `(4, 6)`
- `(1, 2) * 3` -> `(3, 6)`.

## `Block`
A reference to a mindustry block.

## `Unit`
A reference to a mindustry unit.

## `Team`
An enum - mindustry team.

## `UnitType`
A content enum - type of a mindustry unit.

## `ItemType`
A content enum - type of a mindustry item.

## `BlockType`
A content enum - type of a mindustry block.

## `LiquidType`
A content enum type of a mindustry liquid.

## `Controller`
An enum - unit controller type.

## `Content`
An union type of all content enums.

## `Range`
A range between two numbers.
