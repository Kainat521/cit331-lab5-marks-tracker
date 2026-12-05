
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
## Storage and security

1. The hostile record did not appear because `loadRecords` filters every item through `isValidRecord`, which uses `validateRecord` to reject any course code that does not match `^[A-Z]{3,4}\d{3}$`.
2. Validating on load (`isValidRecord`) stopped the bad data from ever entering the `records` array, while `textContent` ensures any text rendered into the DOM is treated as plain text rather than executable HTML.
3. Client-side validation is never enough on its own because anyone can bypass browser scripts or edit `localStorage` and network requests directly, so a server must always re-validate incoming data.
## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | `double(4)` returned `undefined` | Arrow function used `{}` braces without a `return` keyword | Removed braces: `const double = (n) => n * 2;` |
| 2 | `sortNumbers` returned `[1, 10, 100, 9]` | Default `.sort()` compares numbers alphabetically as strings | Added numeric compare function: `.sort((a, b) => a - b)` |
| 3 | `isPass(50)` returned `false` | Used `>` instead of `>=`, excluding an exact score of 50 | Changed condition to `percentage >= 50` |
| 4 | `total([1, 2, 3])` returned `NaN` (`null` in JSON) | Loop used `i <= numbers.length`, reading `undefined` past the end | Changed loop condition to `i < numbers.length` |
| 5 | `average([])` threw a TypeError | Calling `.reduce()` on an empty array with no initial value throws | Returned `0` when `numbers.length === 0` and passed `0` as initial value |
| 6 | `removeId` returned all items with `id` overwritten to `1` | Used assignment `=` instead of strict inequality `!==` | Changed callback condition to `item.id !== id` |
| 7 | `cheapNames` returned `undefined` | `.forEach()` returns `undefined` instead of a transformed array | Replaced `.forEach()` with `.map(i => i.name)` |
| 8 | `withMarks` modified the original `record` object | `const copy = record` copied the reference instead of cloning | Used spread syntax: `return { ...record, obtained: marks };` |
| 9 | `parseOrEmpty("not json")` threw a SyntaxError | `JSON.parse` throws an uncaught error on invalid JSON text | Wrapped `JSON.parse(text)` in `try/catch` and returned `[]` in `catch` |
| 10 | `isCourseCode("CIT3315")` returned `true` | Regex lacked start `^` and end `$` anchors, matching substrings | Added anchors: `/^[A-Z]{3}\d{3}$/` |