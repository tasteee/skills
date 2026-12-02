---
name: coding-style
description: Apply Hannah's readability and validation rules when writing, editing, refactoring, or reviewing code. Covers TypeScript, React, and Svelte when relevant.
---

# Coding style

- Optimize for low cognitive load, not fewer lines.
- Name every meaningful computation descriptively.
- Make code read top to bottom like short, clear sentences. Keep it flat and explicit. Avoid nested logic, dense conditionals, and clever inline expressions.
- Use early returns only. Never use `else` or `else if`. Rarely nest more than one block deep.
- Never put logic in conditional parentheses. Compute it, name it, then test it.
- Omit braces for a one-line `if`. Use braces for a multiline `if`.
- Never use `while` loops or index-increment loops such as `for i++`. Use `for...of`, `map`, `filter`, or `find`. Avoid dense chains. Use `reduce` only when it is clearly the most readable choice.
- Leave a blank line before any multiline function, object, or call.
- Use arrow functions only. Never use the `function` keyword or classes.
- Give each function one narrow job. Prefer a short function calling small named helpers to a long function with several responsibilities.
- Keep logic out of markup, returns, arguments, and conditions. Compute the value first, name it, then use the name.
- Use only simple ternaries assigned to named variables. Never nest ternaries. Precompute both sides when possible.
- Start boolean names with `is`, `has`, `can`, `should`, `was`, `will`, or `does`.
- Start function names with a verb, such as `get`, `check`, `build`, `validate`, or `handle`.
- Never use `e`, `evt`, `i`, `idx`, `err`, `res`, `req`, `cfg`, or `fn` as names.
- Never destructure parameters or props. Use dot notation, such as `input.firstName` or `props.isValid`.
- Keep async code flat. Prefer `await` to chains, name results, and return early on failure. Never swallow errors silently. Use a broad catch only where the function can handle it.
- Comment sparingly and only for intent, constraints, or non-obvious behavior. Use `//` only. Never use block comments. Aim for about 60 characters per line. Comment before a function only if the name leaves its purpose unclear.
- Never run lint or Prettier. Run builds, type checks, or tests only rarely. Hannah handles validation.

## Example

```ts
const getLabel = (count: number): string => {
  const isEmpty = count === 0
  if (isEmpty) return 'No items'
  const isSingle = count === 1
  if (isSingle) return 'One item'
  const itemCountLabel = `${count} items`
  return itemCountLabel
}
```

## References

- Read [TypeScript](references/typescript.md) for TypeScript work, including TypeScript inside components.
- Read [React](references/react.md) for React work.
- Read [Svelte](references/svelte.md) for Svelte component work.
