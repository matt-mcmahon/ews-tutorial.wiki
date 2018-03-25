 but we know from earlier that the object type isn't super-specific.
Let's tighten our test a bit by checking for a `then` method on the returned object.
Refactor the server instance block so it's like the following:

```js
// ... source/ews.test.js
{
  const server = ews.create()
  const actual = typeof server.then
  const expected = 'function'
  const message = 'invoking ews.create should return a then-able'
  t.same(actual, expected, message)
}
```

Finally, edit source/ews.js so *create* returns a [Promise]:

```js
// source/ews.js
'use strict'

module.exports = {
  create () {
    return Promise.resolve({})
  }
}
```

What's a "then function?
What's a "promise", and why would I want to resolve it?











JavaScript has first-class functions.
What this means is that you can "put" functions anywhere you can put any other value.
You can assign it to a variable, e.g. `const sayHello = function () { return 'hello' }`,
or pass it to another function as a parameter.
Let's rewrite lines 5, 6, and 7, to be more explicit.

First, pull out the test description into a const declaration:

```Javascript
