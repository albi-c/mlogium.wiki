## `num`
A number, supports arithmetic operations.

## `str`
A string.

## tuple
Written as `(type, ...)` - for example `(num, num, (str, str))`.  
Homogeneous tuples can be written as `[count]type` - for example `[3]num` - same as `(num, num, num)`.  
Operators can be used between two tuples or a tuple and a scalar value:
- `(1, 2) + (3, 4)` -> `(4, 6)`
- `(1, 2) * 3` -> `(3, 6)`.
Runtime indexing is supported for homogeneous tuples.
```javascript
let idx = ...;

let tup = (1, 2, 3);

tup[idx] = 6;
// Type casts are required when reading values using tuple indexing.
print(tup[idx] as num);
```
Elements are accessed using zero-indexed attributes.
```javascript
let tup = (1, 2, 3);

// Prints "2".
print(tup.1);

// Slicing can be done. Both ends of the range are inclusive.
// Prints "(2, 3)"
print(tup._1_2)
```
### Attributes
- `reverse` - reverses the tuple - `(1, 2, 3).reverse` -> `(3, 2, 1)`
- `enumerate` - adds indices to the tuple - `("a", "b").enumerate` -> `((0, "a"), (1, "b"))`
- `len` - length of the tuple - `(1, 2, 3).len` -> `3`
- `take` - splits the first element from the rest - `(1, 2, 3).take` -> `(1, (2, 3))`
- `all` - checks if all elements are truthy
- `any` - checks if any of the elements is truthy
- `sum` - sums all of the elements
- `prod` - calculates the products of the elements
### Methods
- `map(func)` - applies `func` to every element of the tuple and creates a new one
- `foreach(func)` - applies `func` to every element of the tuple
- `unpack_map(func)`  
  applies `func` to every element of the tuple while unpacking it, creates a new tuple  
  `((1, "a"), (2, "b").unpack_map(func)` -> `(func(1, "a"), func(2, "b"))`
- `zip(other)` - zips the tuple with another one - `(1, 2).zip(3, 4)` -> `((1, 3), (2, 4))`
- `reduce(func, start)` - reduces values of the tuple using a combination function and start value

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
```javascript
// Created using the `start..end` syntax. Can contain complex expressions.
// "i" ranges from 0 (inclusive) to 10 (exclusive).
for i in 0..5+5 {
    ...
}
```
### Attributes
- `start` - start of the range (inclusive)
- `end` - end of the range (exclusive)

## TypeInfo
Information about a type. Only available as a parameter when using generic functions.
Created using the `type` or `typei` macro.
```javascript
// Get TypeInfo from a value.
#type((1, 2))
// Get TypeInfo from a type.
#typei((num, num))
```
### Attributes
- `callable` - true if the type is `callable`
- `size` - memory cell size of the type
- `unpackable` - true if the type is `unpackable` (for example a tuple)
- `default` - the default value for the type
- `is_null` - true if the type is null
- `iterable` - true if the type is iterable
- `is_condition` - true if the type can be used as a logical condition
- `len` - number of elements, only available for `unpackable` types
- `struct_base` - structure base, only available for struct instance types
- `name` - name of the type, as a string
### Methods
- `same(info)` - true if this TypeInfo is pointing to the same type as the TypeInfo passed as a parameter
- `same_as(value)` - true if this TypeInfo is pointing to the same type as the type of the value
- `can_call(tuple of values)`  
  returns true if the type can be called with parameters given in a tuple  
  `#type(func).can_call((1, "a"))` -> true if `func(1, "a")` is valid  
  only available for `callable` types
