
## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | D1, D2, D3, D5, D4 | D1, D2, D3, D5, D4 |
## Hoisting

Uncaught ReferenceError: Cannot access 'isPass' before initialization

Function declarations (`function percent`) are hoisted completely so they can be called before they appear in the code, whereas `const` arrow functions (`isPass`) remain in the Temporal Dead Zone until initialized.
## this

`read` should be written as a short method (`read() { return this.label; }`) because arrow functions do not have their own `this` binding and inherit `this` from the outer scope.

## Objects and JSON (Task 2)

1. G2 used spread (`{ ...record }`) to create a shallow copy, whereas G3 (`const same = record`) copied the object reference so both variables point to the exact same object.
2. F2 is `undefined` because arrow functions do not bind their own `this`; changing `read` to a standard method `read() { return this.label; }` fixes it.
3. `??` (nullish coalescing) is better than `||` when valid values like `0` or `""` should be kept, since `||` treats all falsy values as missing.
4. `JSON.parse` produced a `SyntaxError`.
5. `JSON.stringify` converts JavaScript objects/arrays into a JSON string for storage, and `JSON.parse` converts that string back into usable JavaScript objects when loading.
## Sorting

Using `[...records]` creates a shallow copy before calling `.sort()`, because `.sort()` mutates arrays in place and would otherwise reorder the original `records` data array when changing the view.
## Validation

Anchors (`^` and `$`) ensure the entire string matches the course code format from start to finish; without `^`, extra invalid characters at the beginning like `123CIT331` would still match the pattern inside the string.