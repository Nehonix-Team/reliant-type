# Function Types

ReliantType introduces powerful runtime and compile-time validation for function signatures using the `fn` type. This feature allows you to define strict contracts for functions within your schema, ensuring that both arguments and return values adhere to specified types during execution.

## Overview

The `fn` type enables you to describe function signatures using a syntax similar to TypeScript arrow functions. These definitions are used to:

1.  **Validate at Runtime**: Wraps the function to strictly enforce argument types, argument count, and return types every time the function is called.
2.  **Infer TypeScript Types**: Automatically generates accurate TypeScript definitions for your IDE, including argument names, types, and return values.

## Syntax

The general syntax follows the pattern:

```typescript
"fn((argument_list) => return_type)";
```

### Components

- **`fn(...)`**: The wrapper indicating a function type.
- **`argument_list`**: A comma-separated list of arguments in the format `name: type`.
- **`return_type`**: The expected return type of the function.

## Features

### 1. Basic Function Signatures

Define functions with specific argument types and return types.

```typescript
const schema = Interface({
  // Function taking a string and returning a boolean
  isValid: "fn((input: string) => boolean)",

  // Function taking two numbers and returning a number
  add: "fn((a: number, b: number) => number)",
});
```

### 2. Optional Arguments

Mark arguments as optional using the `?` suffix on the argument name or type.

```typescript
const schema = Interface({
  // 'context' is optional
  log: "fn((message: string, context?: object) => void)",
});
```

### 3. Rest Parameters (Spread Operator)

Support for variadic functions using the spread operator (`...`). This is fully supported in both runtime validation and TypeScript inference.

```typescript
const schema = Interface({
  // Accepts any number of numeric arguments
  sum: "fn((...numbers: number[]) => number)",
});
```

### 4. The `TYPE` Placeholder

Use `TYPE` as a placeholder for `any`. This is useful when you want to enforce the presence of an argument or a return value without strictly validating its content, or when the type is too complex to describe in a string.

```typescript
const schema = Interface({
  // Accepts a generic input and returns a generic output
  transform: "fn((input: TYPE) => TYPE)",
});
```

### 5. Void Return Type

Use `void` to indicate that the function should not return a value (or that the return value should be ignored).

```typescript
const schema = Interface({
  callback: "fn(() => void)",
});
```

## Runtime Validation Behavior

ReliantType enforces a **Strict Contract** policy for functions. When a function defined in a schema is accessed, it is wrapped in a validation proxy.

- **Argument Count**: Throws an error if required arguments are missing.
- **Argument Types**: Throws an error if an argument does not match its defined type.
- **Return Type**: Throws an error if the function returns a value that does not match the defined return type.

### Example of Validation Failure

```typescript
const config = {
  // Incorrect implementation: returns a string instead of a number
  calculator: (a, b) => "result",
};

const schema = Interface({
  calculator: "fn((a: number, b: number) => number)",
});

const result = schema.parse(config);

// This call will THROW an Error:
// "[ReliantType] Return value validation failed... Expected number, got string"
result.calculator(10, 20);
```

## TypeScript Integration

The `fn` syntax is fully compatible with ReliantType's type inference system.

- `fn((a: string) => number)` infers to `(a: string) => number`
- `fn((...args: string[]) => void)` infers to `(...args: string[]) => void`
- `fn((opt?: string) => boolean)` infers to `(opt?: string | undefined) => boolean`

This ensures that your IDE provides correct autocompletion and type checking for implementation code.
