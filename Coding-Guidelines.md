## Names
## `null` and `undefined`
## General Assumptions
## Style

1. Use arrow functions over anonymous function expressions.
2. Only surround arrow function parameters when necessary. <br />For example, `(x) => x + x` is wrong but the following are correct:
  * `x => x + x`
  * `(x,y) => x + y`
  * `<T>(x: T, y: T) => x === y`
3. Always surround loop and conditional bodies with curly braces.