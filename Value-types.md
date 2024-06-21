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
