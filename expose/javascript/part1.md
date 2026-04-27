1. Line 9 prints `values add: 20`
2. Line 13 prints `final result: 20`
3. Generally you shouldn't use `var` because since it's function-scoped, it can be accessed outside of the specific block of code where it was defined(for example it was declared inside the `if` block of this function but it can be accessed outside of it anyway), which can to unintended results.
4. Line 9 prints `values add: 20`
5. Line 13 produces an error because you're trying to access `result` outside of the block it was defined in, which isn't allowed as declaring `result` with `let` makes it block-scoped.
6. There's an error because you're attempting to change the value of `result` in line 7, which isn't allowed since `result` is a `const` and can't be reassigned after the initial declaration.
7. There will be the same error as the previous part before we reach line 13 since you're attempting to change the value of `result` in line 7.