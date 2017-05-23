We're going to use NPM to manage our our project configuration.
NPM includes numerous commands, including `init` for initializing a new NPM package:

```PowerShell
$ npm init -y

Wrote to C:\Users\Matt\Workspace\echo-tutorial\package.json:

{
  "name": "echo-tutorial",
  "version": "1.0.0",
  "description": "Let's build a node.js web server using test-first methods!",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "Matt McMahon <matt@broken-toys.com> (https://broken-toys.com/)",
  "license": "ISC"
}
```

When you run `npm init` NPM will ask you several questions about your repository, beginning with your project's name and version.
If you pass a `-y` flag to `npm init`, NPM will assume reasonable answers for these questions, using the defaults we set in [Part 1](01.md)
Your answers are stored in the file `package.json`, which should look something like this:

```json
{
  "name": "echo-tutorial",
  "version": "1.0.0",
  "description": "Let's build a node.js web server using test-first methods!",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "Matt McMahon <matt@broken-toys.com> (https://broken-toys.com/)",
  "license": "ISC"
}
```

Don't worry about minor differences;
we'll reconcile anything important as we continue the tutorial.


Bump!
=====

There's one last thing we want to do.

For this tutorial, we're going to have our `package.json` version match the step we're currently on.
(This isn't how you'd [version a "real" project][01], but it works well for a tutorial.)

Since we're on __Step 3__, we want our package to have the version "3.0.0".
We could just edit the version in `package.json` directly, but NPM has a command for this:

```PowerShell
> npm version 3.0.0
v3.0.0
```

NPM will not only incremented our project's major version to 3.0.0, but it will also have Git add a _v3.0.0_ tag to our repository.
To check, type `git tag` at the command prompt.
You should see a new "v3.0.0" tag.
If you'd like to restore your copy of the repository to this point, you can do a `git checkout v3.0.0 -b BranchName`.


[01]:http://semver.org/
