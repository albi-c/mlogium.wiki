Macros can take three types of parameters - `type`, `token`, and `value`.

***

- `#cast(into: type, value: value)` - Cast `value` to type `type`.
- `#import(name: token[string])` - Import a file. Use the `std:` prefix to import from the standard library.
- `#repeat(n: token[number], value: value)` - Create a tuple by repeating `value` `n` times.
- `#op(op: token[operator])` - Create a lambda that takes two parameters and applies `op` on them.
- `#range(n: token[number])` - Create a tuple with numbers ranging from 0 (inclusive) to `n` (exclusive).
- `#generate(n: token[number], func: value)` - Call func with values from 0 to `n` and create a tuple of the results.
- `#static_assert(cond: value, message: token[string])` - Assert than `cond` is truthy at compile time.
- `#type(value: value)` - Create a `TypeInfo` object from `value`.
- `#typei(type: type)` - Create a `TypeInfo` object from `type`.
- `#unroll(n: token[number], func: value)` - Call func with values from 0 to `n`.
