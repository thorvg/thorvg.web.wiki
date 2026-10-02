(Draft)

# Coding Convention

This guide defines the coding conventions followed in the ThorVG Web project. It applies to the TypeScript source files across the packages. For the C++ binding code, please follow the [ThorVG Coding Convention](https://github.com/thorvg/thorvg/wiki/Coding-Convention).

### General

- Use `2` spaces for indentation. (No tabs.)
- Do not add trailing whitespace to code. End every file with a newline.
- End statements with a semicolon.
- Use single quotes for strings. Use template literals when interpolating.

```ts
const name = 'thorvg';              // O
const name = "thorvg";              // X
const label = `engine: ${name}`;    // O
const label = 'engine: ' + name;    // X
```

- Declare variables with `const`. Use `let` only when the variable is reassigned. `var` is not allowed.

```ts
const size = 100;   // O
let frame = 0;      // O, reassigned later
var size = 100;     // X
```

- Compare with `===` and `!==`.

```ts
if (count === 0) return;     // O
if (count == 0) return;      // X
```

- Import external modules first, then project-local modules.

```ts
import { external } from 'external-library';   // 1. External import
import { local } from './local';               // 2. Local import
```

- Use `import type` when only a type is needed.

```ts
import type { MyType } from './types';
```

- Prefer shorter, context-aware names. Avoid prefixes that repeat the enclosing scope.

```ts
// X
interface Button {
  buttonLabel: string;   // 'label' is sufficient within Button
}

// O
interface Button {
  label: string;
}
```

---

### Types

- Do not use `any`. Use `unknown` and narrow it, or declare the actual type.

```ts
// X
function parse(data: any) {
  return data.value;
}

// O
function parse(data: unknown): number {
  if (typeof data !== 'object' || data === null || !('value' in data)) return 0;
  return Number(data.value);
}
```

- Declare parameter and return types on every exported function and public method. Let local variables be inferred.

```ts
// X
export function create(name) {
  // ...
}

// O
export function create(name: string): MyClass | null {
  const item = find(name);   // inferred
  // ...
}
```

- Use `interface` for object shapes and `type` for unions, tuples, and function signatures.

```ts
interface Size {
  width: number;
  height: number;
}

type Mode = 'on' | 'off' | 'auto';
type Pair = readonly [number, number];
type Callback = (value: number) => void;
```

- Use the non-null assertion (`!`) only when the value is guaranteed by the surrounding logic.

---

### Class

- Class names should begin with a capital letter.
- `#` private fields are recommended for state that must not leak outside the class.
- Assign initial values during declaration whenever possible.
- Always specify `override` when overriding a member.

```ts
class Base {
  run(): boolean {
    // ...
  }
}

class MyClass extends Base {
  #count = 0;              // assign an initial value
  #initialized = false;

  override run(): boolean {
    // ...
  }
}
```

---

### Methods / Functions

- Keep method names concise. A verb alone is often enough.

```ts
// X
myObject.translatePosition(10, 20);
myObject.updateValue(30);

// O
myObject.translate(10, 20);
myObject.update(30);
```

- Prefix an intentionally unused parameter with `_`.

```ts
function method(a: number, _b: number, c: number): number {
  return a * c;
}
```

- Reduce cyclomatic complexity. Use early return and `continue` to avoid deep nesting.

```ts
// X
function method(): void {
  if (a) {
    if (b) {
      for (const it of list) {
        if (!it.disabled) {
          // do something
        }
      }
    }
  }
}

// O
function method(): void {
  if (!a) return;
  if (!b) return;

  for (const it of list) {
    if (it.disabled) continue;
    // do something
  }
}
```

- Validate input at the API boundary, or rule out invalid values at the type level.

---

### Asynchronous Code

- Prefer `async` / `await` over `.then()` chains.
- Do not mark a promise with the `void` operator.

```ts
void asyncAction();    // X
asyncAction();         // O, intentionally not awaited
await asyncAction();   // O
```

- Do not use a promise as a condition.

```ts
if (asyncCondition()) action();         // X, asyncCondition() returns a promise
if (await asyncCondition()) action();   // O
```

- Do not `await` a value that is not a promise.

---

### Conditions / Loops

- **if-else**

```ts
if (conditionA) {
  action1();
} else if (conditionB) {
  action2();
} else {
  action3();
}
```

- **switch**: use braces for every multi-line `case` block. End each one with `break` or `return`.

```ts
switch (condition) {
  case 'a': {
    // do something
    break;
  }
  case 'b': {
    // do something
    break;
  }
  default: {
    break;
  }
}
```

- **for-of**: prefer `for...of` when iterating over arrays, maps, and sets. Do not use `for...in` on arrays.

```ts
for (const it of list) {
  action(it);
}
```

---

### Comments

- Comments should be meaningful. Use them to explain complex or non-intuitive logic and omit them otherwise.

```ts
// X: restates the code
const total = width * height;   // multiply width and height

// O: explains the non-obvious reasoning
// round up, since a partial page still needs its own request
const pages = Math.ceil(total / size);
```

- Add a `TODO` comment when code needs to be revisited later.

```ts
// TODO: replace algorithm A with algorithm B
```

- Do not silence the compiler with `@ts-ignore`. Use `@ts-expect-error` with a reason.

```ts
// @ts-ignore                                         // X
// @ts-expect-error: the library type is out of date  // O
```

- Do not commit `console.log()` used for debugging.

