## `std:stream`

Implements streams.

### Structures
- `Stream`
  - static methods:
    - `new(next: fn() -> ?, has: fn() -> num) -> Stream` - Create a new stream.
    - `range(n: num) -> Stream` - Create a stream of numbers ranging from 0 (inclusive) to `n` (exclusive).
    - `generate(f: fn(index: num) -> ?) -> Stream` - Create a stream with values created by calling `f`.
    - `count() -> Stream` - Create a stream counting up from 0.
    - `buildings() -> Stream` - Create a stream of linked buildings.
  - methods:
    - `next() -> ?` - Take the next value.
    - `has() -> num` - Check if a value is available.
    - `map(f: fn(?) -> ?) -> Stream` - Create a stream with `f` called on each of the values.
    - `map(f: fn(?, ...) -> ?) -> Stream` - Create a stream with `f` called on each of the values, unpacking them as parameters.
    - `zip(g: Stream) -> Stream` - Create a stream of tuples with values zipped from this generator and `g`.
    - `enumerate() -> Stream` - Create a stream if tuples with indices and values.
    - `peek(f: fn(?) -> ()) -> Stream` - Create a stream. When a value is taken, `f` is called on it.
    - `foreach(f: fn(?) -> ())` - Call `f` on each value, consuming all values.
    - `reduce(f: fn(?, ?) -> ?, s: ?) -> ?` - Reduce values of the stream using function `f` with starting value `s`.
    - `sum() -> ?` - Calculate the sum of values.
    - `prod() -> ?` - Calculate the product of values.
    - `consume()` - Consume all values.
    - `count()` - Count number of values in the stream, consuming all values.
    - `all()` - Check if all values are truthy, consuming them until a falsy one is found.
    - `any()` - Check if any of the values is truthy, consuming them until a truthy one is found.
    - `limit(n: num) -> Stream` - Create a stream with number of values limited to `n`.
    - `skip() -> Stream` - Create a stream, skipping one value.
    - `skip_n(n: num) -> Stream` - Create a stream, skipping `n` values.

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
