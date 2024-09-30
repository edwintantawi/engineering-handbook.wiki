# Declaration

To declare a variable, use the `let` or `const` keyword, avoid using the `var` keyword.

1. Use the `const` keyword whenever possible, this makes it easier for readers to immediately know that the variable will not change.
2. Use the `let` keyword only when we realize that we will/have changed the variable after it has been declared.

> 🔵 **Tips**: Always use `const` first when declaring a variable, and change it to `let` only when we want to change the value of the variable to avoid using `let` on a variable that doesn't change. _Let typescript tell us if we need to change it to the _let_ keyword_

## Naming Convention
### Let
For the keyword `let` we use the `camelCase` writing format which is marked with a lowercase letter at the beginning, and using an uppercase letter at the beginning of the next word.

❌ **Bad**:
```ts
let User = '...';
let User_Input = '...';
let usertransactionhistoy = '...';
```

✅ **Good**
```ts
let user = '...';
let userInput = '...';
let userTransactionHistory = '...';
```

### Const
There are two types of naming uses for the const keyword:
1. [`SCREAMING_SNAKE_CASE`] If the value is constant and is written directly (_not a reference or calculation from another place that can change_). Characterized by the use of capital letters on all letters and each word is separated by an underscore "`_`".
   * Static or hardcoded values.
   * Variables _cannot be changed_ and their _values always be the same at all times_.
   * If there is a reference to other sources, check again whether the reference is static and will always produce the same value or not.
   * If there is a calculation, check again whether the reference from the calculation is static and will always produce the same value or not.
   * There is no condition on the variable (`ternary operator`).
2. [`camelCase`] If it is not included in the first criteria, then we use `camelCase` as in the `let` keyword.
   * The value comes from somewhere else.
   * Variables _can't be changed_ but their _values ​​can be different each time_.

❌ **Bad**:
```ts
// 1. The value of PI (3.14) will always remain the same (constant)
const pi = 3.14;

// 2. The value 'af' will always remain the same (constant)
const auth_flag_key = 'af';

// 3. The following cannot be said to be constant
// because its value can change due to references to other places
const TRANSACTION_STATUS =
  transactionData.code === '001'
  ? 'PENDING' : 'COMPLETED';

// 4. The value ​​can be different each time.
const FILTER_QUERY = router.query.filter;
```

✅ **Good**
```ts
const PI = 3.14;

const AUTH_FLAG_KEY = 'af';

const transactionStatus =
  transactionData.code === '001'
  ? 'PENDING' : 'COMPLETED';

const filterQuery = router.query.filter;
```

# Meaningful Names
Choose descriptive names that accurately reflect the **variable's purpose**. This enhances code _readability_ and _maintainability_.

## No Magic Numbers

Often we need to use a value such as a number, maybe at first we know what the number means, but it is necessary to understand it from the reader's perspective and in the future we will very easily forget it.

What can we do? we can extract the value to a **variable** and give it an **appropriate name**.

❌ **Bad**:
```ts
// 1. What is y, and why it's 90?
// The name is unclear and has no meaning to the variable value
const x = 90;

// 2. What is 86400?
if(user.creationTime > 86400) {
  // ...
}

// 3. Why apple is 30?
// Variable names do not reflect variable values
const apple = 30;
```

✅ **Good**
```ts
// 1. We can easily know that 90 is the discount percentage.
const discountPercentage = 90;

// 2. Aha... we know that 86400 is the number of seconds in a day.
const dayInSeconds = 86400;
if(payment.creationTime > dayInSeconds) {
  // ...
}

// 3. Oh, 30 is the number of apples.
const numberOfApples = 30;
```

## Represent Boolean Value
The **boolean** data type (`true`/`false`) is a data type that will be encountered very often. The way we name boolean variables will reduce the need for readers to think hard to find out the meaning of boolean. There are several approaches we can take:

### Prefix
To make it easier for us to name a boolean variable, and to make it easier for readers to know that the variable has a boolean value, it is best to add a prefix such as "`is`", "`has`", "`should`", or "`can`" to the variable name.

❌ **Bad**:
```ts
const active = true;
const reAuthenticate = false;
const makePayment = true;
```

✅ **Good**
```ts
const isActive = true;
const shouldReAuthenticate = false;
const canMakePayment = true;
```

### Positive Approach
Always approach from the **positive side** in your naming conventions. This is easier to understand because you are involving booleans, which means thinking about truth. If it is truth by default, there is less friction in thinking and analyzing the variables and values ​​within it.

❌ **Bad**:
```ts
const isNotActive = true;
const shouldNotBeAllowed = false;
const canNotMakePayment = true;
```

✅ **Good**
```ts
const isActive = false;
const shouldBeAllowed = true;
const canMakePayment = false;
```