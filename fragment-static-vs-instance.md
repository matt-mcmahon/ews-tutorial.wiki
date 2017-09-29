Static Method?
==============

In JavaScript you can assign any [value] to an object property.
A [method] is simply an object property that has a function as it's value.
For example, here's a simple object that has an *instance method*:

```js
const foo = {
  name: 'foo',
  greet () {
    return `${this.name} says, "Hi!"`
  }
}

foo.greet() //-> 'foo says, "Hi!"'
```

The `greet` function refers to `this` internally;
that's what makes it an **instance** method.
It needs to be attached to an object -- the instance -- in order to behave as expected.
If you try:

```js
const bar = {
  name: 'bar',
  greet: foo.greet
}

bar.greet() //-> 'bar says, "Hi!"'
```

The instance method, *greet*, will pull *name* from *bar* and output something sensible.
Now try:

```js
const sayHi = foo.greet
sayHi() // -> ???
```

You'll either get the message 'undefined says, "Hi!"',
or (if you're in [strict mode][strict]) you'll have an unhandled error.
An unhandled error is bad enough, but worse outcomes are possible.
If you're not careful you can accidentally mutate state
and create a bug that's very difficult to track down.

For our module, we will only export *static methods*.
Unlike instance methods, static methods don't use `this` to create a dynamic binding to a parent object.
Any references they need will be static.
For example:

```js
const foo = {
  name: 'foo',
  greet () {
    return `${foo.name} says, "Hi!"`
  }
}

const bar = {
  name: 'bar',
  greet: foo.greet
}
bar.greet() //-> 'foo says, "Hi!"'

const fooSaysHi = foo.greet
foo.greet() //-> 'foo says, "Hi!"'
```

Here, `foo.greet` doesn't rely on `this`, and instead references `foo` directly.
No matter how we call it, the function referenced originally as `foo.greet` will return 'foo says, "Hi!"'.
This is true if we assign the `greet` method to another object,
and also when we extract the *greet* method from *foo* as a stand-alone variable.

> ### Note:
> In this example, we can mutate `foo.name` and assign a value
> (e.g. `foo.name = "bob"`).
> This will change the output of `fooSayHi` and `bar.greet`.
> We have options that let us prevent mutation
> or make sure the function always uses the original value for name,
> but that's a discussion for later!

This sacrifices flexibility for predictability,
a trade-off that is often worthwhile.
