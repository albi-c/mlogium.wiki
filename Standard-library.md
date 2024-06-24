## `std:gen`

Implements generators.

### Structures
- `Gen` of `?`
  - *wraps a tuple of two lambdas*
  - static methods:
    - `new(next: fn() -> ?, has: fn() -> num) -> Gen` - Create a new generator.
    - `range(n: num) -> Gen` - Create a generator of numbers ranging from 0 (inclusive) to `n` (exclusive).
    - `generate(f: fn(index: num) -> ?) -> Gen` - Create a generator with values created by calling `f`.
    - `count() -> Gen` - Create a generator counting up from 0.
    - `buildings() -> Gen` - Create a generator of linked buildings.
  - methods:
    - `next() -> ?` - Take the next value.
    - `has() -> num` - Check if a value is available.
    - `map(f: fn(?) -> ?) -> Gen` - Create a generator with `f` called on each of the values.
    - `map(f: fn(?, ...) -> ?) -> Gen` - Create a generator with `f` called on each of the values, unpacking them as parameters.
    - `zip(g: Gen) -> Gen` - Create a generator of tuples with values zipped from this generator and `g`.
    - `enumerate() -> Gen` - Create a generator if tuples with indices and values.
    - `peek(f: fn(?) -> ()) -> Gen` - Create a generator. When a value is taken, `f` is called on it.
    - `foreach(f: fn(?) -> ())` - Call `f` on each value, consuming all values.
    - `reduce(f: fn(?, ?) -> ?, s: ?) -> ?` - Reduce values of the generator using function `f` with starting value `s`.
    - `sum() -> ?` - Calculate the sum of values.
    - `prod() -> ?` - Calculate the product of values.
    - `consume()` - Consume all values.
    - `count()` - Count number of values in the generators, consuming all values.
    - `all()` - Check if all values are truthy, consuming them until a falsy one is found.
    - `any()` - Check if any of the values is truthy, consuming them until a truthy one is found.
    - `limit(n: num) -> Gen` - Create a generator with number of values limited to `n`.
    - `skip() -> Gen` - Create a generator, skipping one value.
    - `skip_n(n: num) -> Gen` - Create a generator, skipping `n` values.

## `std:math`

Implements vectors and matrices.

### Structures
- `Vec2` of `[2]num`  
  `Vec3` of `[3]num`  
  `Vec4` of `[4]num`
  - static methods:
    - `new(x: num, y: num, [z: num], [w: num]) -> VecN`
    - `of(n: num) -> VecN`
    - `zero() -> VecN`
  - methods:
    - `dot(other: VecN) -> num`
    - `length() -> num`
    - `mul(mat: MatN) -> VecN`

- `Mat2` of `[2]Vec2`  
  `Mat3` of `[3]Vec3`  
  `Mat4` of `[4]Vec4`
  - static methods:
    - `new(a: VecN, b: VecN, [c: VecN], [d: VecN]) -> MatN`
    - `zero() -> MatN`
    - `scale(s: VecN) -> MatN`
    - `identity() -> MatN`
  - methods:
    - `mul(vec: VecN) -> VecN`

## `std:marker`

Nicer API for markers (`makemarker`, `setmarker` functions).

### Structures
- `Marker`
  - static methods:
    - `shapeText(id: num, x: num, y: num, replace: num) -> Marker`
    - `point(id: num, x: num, y: num, replace: num) -> Marker`
    - `shape(id: num, x: num, y: num, replace: num) -> Marker`
    - `text(id: num, x: num, y: num, replace: num) -> Marker`
    - `line(id: num, x: num, y: num, replace: num) -> Marker`
    - `texture(id: num, x: num, y: num, replace: num) -> Marker`
    - `quad(id: num, x: num, y: num, replace: num) -> Marker`
  - methods:
    - `remove()`
    - `world(enabled: num) -> Marker`
    - `minimap(enabled: num) -> Marker`
    - `autoscale(enabled: num) -> Marker`
    - `pos(x: num, y: num) -> Marker`
    - `endPos(x: num, y: num) -> Marker`
    - `drawLayer(layer: num) -> Marker`
    - `color(color: num) -> Marker`
    - `radius(radius: num) -> Marker`
    - `stroke(width: num) -> Marker`
    - `rotation(angle: num) -> Marker`
    - `shape(sides: num, fill: num, outline: num) -> Marker`
    - `arc(start: num, end: num) -> Marker`
    - `flushText(fetch: num) -> Marker`
    - `fontSize(size: num) -> Marker`
    - `textHeight(height: num) -> Marker`
    - `labelFlags(background: num, outline: num) -> Marker`
    - `texture(name: str) -> Marker`
    - `texturePrintFlush() -> Marker`
    - `textureSize(width: num, height: num) -> Marker`
    - `posi(index: num, x: num, y: num) -> Marker`
    - `uvi(index: num, x: num, y: num) -> Marker`
    - `colori(index: num, color: num) -> Marker`
