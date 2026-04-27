1. Line 12 prints `3`. The for loop on line 6 stops running once the condition `i < prices.length` fails, which is when `i < 3` fails. i starts at 0 and increments until it reaches 3, at which point the for loop stops and the value of i is 3. Since i was declared as `var`, it's function-scoped and can be accessed outside of the for loop, so we can access it even after the loop finishes as long as it's in the same function.
2. Line 13 prints `150`. The last iteration of the for loop stores discountedPrice = prices[2] * (1 - discount) = 300 * (1 - 0.5) = 150, which is the final value of discountedPrice after the loop finishes. We can access it anyway since it was declared as `var`, so it doesn't matter it was declared inside the for loop because we can access it after the loop as long as it's in the same function.
3. Line 14 prints `150`. The last iteration of the for loop stores the last updated value of discountedPrice into finalPrice, which is 150. finalPrice was declared as `var` at the beginning of the function, so it can be accessed and updated anywhere in the function.
4. This functions returns `[50, 100, 150]`. Line 9 pushes the discounted price of each item into the discounted array. 
5. Line 12 results in an error because `i` was declared with `let` this time, so it can't be accessed outside of the for-loop block since it's block-scoped.
6. Line 13 results in an error because `discountedPrice` was declared with `let` inside the for loop block, so it can't be accessed outside of the block since it's block-scoped.
7. Line 14 will print `150`. Since it was declared with `let` at the beginning of the function, its block is the entire function,so it can be accessed and updated anywhere. 
8. This function returns `[50, 100, 150]`. Line 9 pushes the discounted price of each item into the discounted array. Since discounted was declared at the beginning of the function with `let` it can be accessed and updated in the scope of the function.
9. Line 11 results in an error because `i` was declared with `let`, so it can't be accessed outside of the for-loop block since it's block-scoped.
10. Line 12 print `3`, which is the length of the prices array. `length` is declared as a constant assigned to `prices.length` at the beginning of the function and not attempted to be changed anywhere else, so there are no errors.
11. The function returns `[50, 100, 150]`. We can still change the array's contents even though it's declared as a `const`, as long as we don't reassign the variable itself to a different array, so pushing the discounted prices of each item is still allowed.
12. 
    - A. student.name 
    - B. student['Grad Year']
    - C. student.greeting()
    - D. student['Favorite Teacher'].name
    - E. student.courseLoad[0]
13. 
    - A. `'3' + 2` = `'32'` because adding with a string leads to string concatenation, so int 2 is converted to string.
    - B. `'3' - 2` = `1` because subtracting with a string leads to numeric subtraction, so string '3' is converted to int.
    - C. `3 + null` = `3` since null is treated as 0 in numeric operations. 
    - D. `'3' + null` = `'3null'` because adding with a string leads to string concatenation, so null is converted to the string 'null'.
    - E. `true + 3` = `4` since true maps to 1 so it's treated as 1 + 3.
    - F. `false + null` = `0` since false maps to 0 and null is treated as 0 in numeric operations.
    - G. `'3' + undefined` = `'3undefined'` because adding with a string leads to string concatenation, so undefined is converted to the string 'undefined'.
    - H. `'3' - undefined` = `NaN` since subtracting from a string leads to numeric subtraction, but undefined can't be converted to a number so it's NaN.
14. 
    - A. `'2' > 1` is `true` because comparing a string and a number converts '2' to the number 2, so it's just comparing 2 > 1.
    - B. `'2' < '12'` is `false` because comparing two strings compares them lexicographically,and since 2 comes after 1, `'2' < '12'` is false.
    - C. `2 == '2'` is `true` because `==` does type coercion so strings are converted to numbers, which does 2==2.
    - D. `2 === '2'` is `false` because `===` doesn't do type coercion so it's comparing a number and a string, which are different types.
    - E. `true == 2` is `false` since true maps to 1 and 1 does not equal 2.
    - F. `true === Boolean(2)` is `true`. Boolean(2) makes any non-zero number true, so it's true === true.
15. The main difference is that `===` checks for both value equality and type equality without doing type coercion, while `==` checks for value equality with type coercion. 
16. see `expose/javascript/part2-question16.js`
17. This function returns `[2,4,6]`. After newArr is declared, the for loop has the callback function that pushes the double of each element in `array` into `newArr`. 
18. see `expose/javascript/part2-question18.js`
19. The code prints 1, then 4, then 3, and lastly 2. `console.log(1)` and `console.log(4)` are called synchronously, so they're printed first. setTimeout is asynchronous, so `console.log(3)` with a delay of 0 still prints after the synchronous code, and `console.log(2)` with a delay of 1000 prints last.