## Declaration

To declare a variable, use the `let` or `const` keyword, avoid using the `var` keyword.

1. Use the `const` keyword whenever possible, this makes it easier for readers to immediately know that the variable will not change.
2. Use the `let` keyword only when we realize that we will/have changed the variable after it has been declared.

> 🔵 **Tips**: Always use `const` first when declaring a variable, and change it to `let` only when we want to change the value of the variable to avoid using `let` on a variable that doesn't change. _Let typescript tell us if we need to change it to the _let_ keyword_

## Meaningful Names
Choose descriptive names that accurately reflect the **variable's purpose**. This enhances code _readability_ and _maintainability_.

❌ **Bad**:
```ts
// What is x, and y?
// The name is unclear and has no meaning to the variable value
const x = 10;
const y = 20;

// Why apple is 30?
// Variable names do not reflect variable values
const apple = 30;
```

✅ **Good**
```ts
const dayInSeconds = 86400;
const isToday = true;

const account = {
  id: 'xyz',
  username: 'John Doe',
}
```