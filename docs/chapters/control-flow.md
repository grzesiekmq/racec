# Chapter 3 – Control Flow

## 3.1 Conditional Statements

Race uses the `if` statement to execute code conditionally.

```rust
if (x > 0) {
    x = 10;
}
```

The condition is evaluated before the block executes. If it is true, the statements inside the block are executed.

## 3.2 Comparison Operators

Comparison operators are used to compare values.

Examples from Race programs include:

| Operator | Meaning |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal to |
| `>=` | Greater than or equal to |

Example:

```rust
if (x < width) {
    x += 1;
}
```

## 3.3 While Loops

The `while` statement repeats a block of code as long as its condition is true.

```rust
let x = 0;

while (x < 10) {
    x += 1;
}
```

The condition is checked before each iteration.

## 3.4 Nested While Loops

While loops can be nested inside other while loops.

This is useful for operations involving two-dimensional data, such as image processing.

```rust
let y = 0;

while (y < height) {
    let x = 0;

    while (x < width) {
        let index = y * width + x;

        x += 1;
    }

    y += 1;
}
```

The outer loop processes rows, while the inner loop processes individual columns.

## 3.5 Assignment Operators

Race supports assignment operations for modifying variables.

Examples:

```rust
x = 10;
x += 1;
x -= 1;
```

The compound assignment operators update the existing value.

## 3.6 Logical Operators

Logical operators allow conditions to be combined or inverted.

The `!` operator negates a boolean expression.

```rust
while (!glfwWindowShouldClose(window)) {
    glfwPollEvents();
}
```

The loop continues while the window should remain open.

## 3.7 Arithmetic Operators

Arithmetic operators are used to perform calculations.

Examples:

```rust
let a = 10;
let b = 5;

let sum = a + b;
let difference = a - b;
let product = a * b;
let quotient = a / b;
```

Arithmetic operations are fundamental to graphics programming, physics calculations, and ray tracing.