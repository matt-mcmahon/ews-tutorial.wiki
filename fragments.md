
🌌 On the Fourth Day, the Developer Created an API
===================================================



> ### 📦 Blocks
>
> Notice that we enclosed our assertion in a pair of curly braces.
> This is called a [block statement][09].
> Any number of statements between a pair of braces is a block.
> Beginning with [ES6] new declarations within a block are isolated from the code outside.
> This allows us to reuse variable names immutably.
> We can explicit declare which statements are are `actual` and `expected`,
> without accidentally pulling in a value from an earlier test.
> While a bit verbose, this helps us write clear test cases.
>
> When I ask you to add an _assertion block_, a block statement like the one above is what I'm referring to.
> Each `test` may have several assertion blocks
> if we want to exercise multiple properties of the same function or other unit.

