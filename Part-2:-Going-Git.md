Now that our developer environment is setup, we can begin building our project.
Our first step will be to initialize a new Git repository and NPM module.

I'll be using [Git][01] to manage our source code and [NPM][02] to manage our project's configuration. Today, we'll be discussing Git.


Projects, Projects, Everywhere!
===============================

When I begin a new project, I like to start with an empty folder.
I'll generally create a new project folder inside a _Workspace_ folder in my home director.
For example, I'll open a console and type:

```PowerShell
> mkdir ~/Workspace/echo-tutorial

    Directory: C:\Users\Matt\Workspace


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----        5/21/2017   9:18 PM                echo-tutorial
```

This is the convention I use, but you should feel free to create your project folder wherever it makes sense to you.
From here on, when I write a console command, it will be relative to the project folder.

Let's change directory into our project folder now, and initialize a Git repository:

```PowerShell
> cd ~/Workspace/echo-tutorial
> git init
Initialized empty Git repository in C:/Users/Matt/Workspace/echo-tutorial/.git/
```


README My Writes
================

We have a Git repository, but nothing to track.
Lets fix that.

One of the first files you'll want is a `README.md` file for your project.
By convention, read-me files contain a simple description of the project in [markdown][03] format.

My `README.md`:

```markdown
Let's build a node.js web server using test-first methods!

Download the latest version of the project files on [GitHub][01] or read the tutorial [here][02].

[01]: https://github.com/lostcreation/echo-tutorial
[02]: https://github.com/lostcreation/echo-tutorial-docs
```

Now that we have a `README.md` file, we can begin tracking changes to it.
We'll use Git's `add`, `status`, and `commit` commands to track changes to our project files, starting with `README.md`.

Let's begin by seeing what our repository looks like:

```PowerShell
> git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)

        README.md

nothing added to commit but untracked files present (use "git add" to track)
```

Git's `status` command gives you basic information about the current state of the repository.
From the output above, we can see that we're:

1. On branch "master".
2. That we have 1 _untracked_ files, `README.md`.
3. That nothing's been "added to commit".

We want Git to track changes to `README.md`.

```PowerShell
> git add README.md

```

Nothing appears to happen, but that's deceptive;
`git add` only produces output if there's a problem.
We can use `git status`, again, to see how our project's state has changed:

```PowerShell
> git status

On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   README.md
```

`README.md` is now _staged_, or waiting "to be committed".

Staging is one of Git's more esoteric features.
When you stage a file, Git takes a snapshot of the file as it currently exists.
If you make further changes, git will show those as `untracked`.

When you stage a file, you place it into a sort of limbo.
This affords you an opportunity to review the commit, make further changes, abort the changes, or otherwise clean up your code before committing.

Everything looks good, though, so let's commit now:

```PowerShell
> git commit
```

Git hasn't recorded your changes yet.
Instead, it wants a _commit message_, and has (conveniently) opened a text editor for that purpose:

```PowerShell
# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
# On branch master
# Changes to be committed:
#       new file:   README.md
```

Git populates the commit message with several comments that provide context and brief instructions.
Any line that begins with a `#` character is a comment, and will not be added to the commit message.
If a message is blank after Git removes comments, it will abort the commit.


Listen to my message of a `commit` named Jed
============================================

Commit messages can be as long or as short as you like, but it's usually best to keep the first line in your message brief.
You can use additional lines to record more details, if necessary.

Remember, commit messages are the primary way you have to communicate to other developers — including your future self!
The best commit messages are concise but thorough.

Enter a short description of your changes now.
You may want to start by editing the "Changes to be committed".
For example:

```PowerShell
# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
# On branch master
# Changes to be committed:
New File: README.md
```

Once you're satisfied with your commit message, save your changes and close the editor.
`commit`'s output will continue:

```PowerShell
> git commit
[master ebc544e] New File: README.md
 1 file changed, 6 insertions(+)
 create mode 100644 README.md
```

We're now tracking changes to `README.md`!
You can safely make changes, experiment, and even delete the file;
Git will keep it safe.

> __Note__:
> There's a lot we could talk about with Git, but I'm not planning to go into more depth than this.
> If you're curious, I'd highly recommend watching the videos at [git-scm.com/doc][04] and reading the _Pro Git_ book you'll find there.

That's all, for now. I'll see you soon for [Part 3](03.md)!


[01]:git
[02]:npm
[03]:markdown
[04]:https://git-scm.com/doc
