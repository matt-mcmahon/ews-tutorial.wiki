For this tutorial, I'm going to demonstrate a [test-first design method][1].
To do this, we'll need pick a test harness before we write a single line of actual code.
(Don't worry, we'll be writing code soon!)


Install a Test Harness
======================

Node has an [assertion library][2], but it's awkward to use as a test-harness, so we'll want to dip into the Node/NPM ecosystem for something suitable.

A quick NPM search will show that if there's any topic that's more divisive than coding style, it's picking a test harness!
(I'm lying. Nothing's more divisive than coding style.)

I'm going to continue with the "keep it simple" theme:

1. We want a test harness that's transparent.
   No magic globals, no complicated state.
2. Our test output should be fast and pretty, but not at the expense of utility.
3. We want first-class [Promise][3] support.

With these constraints in mind, I've picked _blue-tape_ and _tap-spec_ to use for our tests.
[Blue Tape][4] is a test-anything-protocol (or [TAP][5]) test harness with good promise support.
[TAP Spec][6] is a TAP summarizer, which is a fancy way of saying it makes TAP output pretty.
Let's install these two packages as _devDependencies_ now:

```PowerShell
$ npm i -D blue-tape tap-spec
```
NPM will go through the long process of downloading the requested packages like it did when we installed _Standard_ in [Step 2](02.md).
When it finishes, your `package.json` file should look similar to the following:

```json
{
  "name": "echo-tutorial",
  "description": "Let's build a node.js web server using test-first methods!",
  "version": "3.0.0",
  "main": "src/index.js",
  "directories": {
    "doc": "doc"
  },
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Matthew W. McMahon",
  "license": "MIT",
  "devDependencies": {
    "blue-tape": "^1.0.0",
    "standard": "^8.4.0",
    "tap-spec": "^4.1.1"
  }
}
```

We'll want to make one change to our `package.json` right away.
Now that we have a test harness, we can write a real test command.
Replace the `scripts.test` key's value with the following:

```json
{
  ...
  "scripts": {
    "test": "blue-tape src/**/*-test.js | tap-spec"
  }
  ...
}
```

You've just written an NPM Script. Impressive!

Alright, you probably don't feel all that impressed &mdash; but you should!
NPM scripts are a powerful tool for development.



NPM Scripts
===========

An NPM "script" is actually a terminal command.
This command is saved under the `package.json` file's `script` key.
What makes NPM scripts special, is that __NPM is aware of your developer dependencies__.
By leveraging NPM to run our commands, we can avoid installing project-specific software on our development computer.

After installing our test harness, we wrote this `test` script:

```PowerShell
blue-tape src/**/*-test.js | tap-spec
```

Let's break this command down:

1. The `blue-tape` command was installed as a local, developer dependency when we installed the _Blue Tape_ package.
2. It takes a string describing the files that make up our test suite.
   For example, the blurb `src/**/*-test.js` tells `blue-tape` that we want it to find all of the files with names ending in `-test.js`, looking inside the `src` directory and all of its sub-directories.
4. `blue-tape` will then process each of those script files, essentially by running a `node` command for each file it finds.
5. Finally, output from these tests is pipped through the `tap-spec` command. Like `blue-tape`, `tap-spec` was installed as a local, developer dependency when we installed the _Tap Spec_ package.

If you've been following along, the commands `blue-tape` and `tap-spec` should __not__ be global commands.
If you open a terminal and try to run them as-is, the commands should fail because your terminal does not know where to find them.

NPM, however, does know where to find these commands (it put them there) and it can tell your terminal how to run them.
This is true for any package that you install using NPM.
If you write an NPM script that uses it, you won't need to instal it globally, or include the full path to the executable.
Nice!

To help drive this point home, lets add a couple new scripts to our package.

We installed _Standard_ back in [Step 2](02.md) but didn't actually do anything with it.
Let's fix that by adding a `lint` script to our `package.json` file, and set it's value to `standard src/**/*.js`.
Now you'll be able to type `npm run lint` at a terminal and NPM will have Standard verify every JavaScript file in your `src` folder &mdash; both our tests and project files.

Next, we'll want to make sure we lint our project every time we test it.
NPM makes this easy, too.
Add the key `scripts.pretest` and set it's value to `npm run lint`.
Now, when you run `npm test`, NPM will verify that our source code complies with the _Standard_ specification before running our unit/etc. tests.

All together, our `scripts` key should look like this:

```json
{
  "scripts": {
    "lint": "standard src/**/*.js",
    "pretest": "npm run lint",
    "test": "blue-tape src/**/*-test.js | tap-spec"
  }
}
```

Lets try it out now.
Open a terminal and run `npm test`:

```PowerShell
PS> npm test

> echo-tutorial@3.0.0 pretest C:\Users\Matt\Workspace\echo-tutorial
> npm run lint


> echo-tutorial@3.0.0 lint C:\Users\Matt\Workspace\echo-tutorial
> standard src/**/*.js


> echo-tutorial@3.0.0 test C:\Users\Matt\Workspace\echo-tutorial
> blue-tape src/**/*-test.js | tap-spec



npm ERR! Test failed.  See above for more details.
```

It failed? Yes it did &mdash; but that's a __good__ thing!

One of the principles of test-first is that you don't write any code unless you have a failing test.
We have a failing test, so let's write some code!

Create a `src` folder if you don't already have one, and add a file named `server-test.js` with the following contents:

```JavaScript
const test = require('blue-tape')

test('server-test.js', t => {
  t.pass('We finally have a passing test!')
  t.end()
})
```

Run `npm test` again, and you should see this lovely output:

```PowerShell
> npm test

echo-tutorial@3.0.0 pretest C:\Users\Matt\Workspace\echo-tutorial
npm run lint


echo-tutorial@3.0.0 lint C:\Users\Matt\Workspace\echo-tutorial
standard src/**/*.js


echo-tutorial@3.0.0 test C:\Users\Matt\Workspace\echo-tutorial
blue-tape src/**/*-test.js | tap-spec


  server-test.js

    √ We finally have a passing test!


  total:     1
  passing:   1
  duration:  19ms
```

Horrah!
We have four lines of code and a passing test!

I'll forgive you if you don't feel _quiet_ that excited.
I promise, in [Part 4](04.md), things start to get really interesting.


[1]:test-first-design
[2]:node-assert
[3]:Promise
[4]:blue-tape
[5]:TAP
[6]:tap-spec
