Thanks for checking out my _Let's Build_ tutorial!

I'm going to walk you through building _Echo Web Server_, or _EWS_ (queue obligatory punny mascot!) on the [Node.js™][01] platform.
Our little server will do two things:

1. It will respond to any request with a simple web page that describes the request.
2. It will log the request to standard out.

Exciting?
Not particularly.
But there's a few reasons I wanted to write yet-another-node-tutorial:

__First__,
Many JavaScript tutorials require complex tooling.
While there are good reasons for tooling, there's value in a simpler, modern tutorial that shows what we can do without transpilers, packagers, and the like.
We will be building our project on the latest Node release and using all the latest JavaScript features, but we will not use [Babel][10] or any complicated build process to build or compile our code.

__Second__,
I haven't used [test-first][02] from start to finish in a project, and this was a simple (but still useful) project to learn the process.

__Third__,
I wanted a project that depended as little as possible on third party code.
This isn't a general best practice for Node, but I wanted to illustrate how things worked, without some of the wonderful ✨magic✨ that adding third-party code can bring.

This constraint will also help make our project easier to deploy.
For production, we won't have any NPM dependencies at all.
For development, we're going to limit ourselves to a few testing and code quality NPM packages.

__Finally__,
I wanted an example that adhered to Node's "best practices" (as I understand them).
This is going to be a learning process for both of us;
so if I do something stupid, kindly let me know!
One consequence of this is that __we will not use any global packages__, not even for development.
Every NPM dependency &ndash; including command line utilities &ndash; will be installed local to our project.

Few Node tutorials ask you to work this way, so this may be your first introduction to this practice.
Recent releases of NPM make this practice trivial, however, so now's a great time to start avoiding global packages!



📀
Required Software
=================

Sticking with the minimalist theme, there are only two programs you absolutely need to have installed on your development machine:

1. [Node.js][01], v9 or newer.
2. [Git Source Control Manager][03], v2.12.0 or newer.

Earlier versions may work in some cases, but we will be targeting Node.js version 9.
Our code will run natively on Node 9 without any translation or compilation steps.
This will let us use many modern JavaScript features without a build step.



⚙
Recommended Settings
====================

If you're installing Node or Git for the first time, I recommend configuring a couple of global settings so these programs can properly attribute you.
Specifically, Node and Git should know your name, email address, and url (if any).
This is easily done with a few console commands.

Let's configure NPM first. Open a shell (terminal, or command prompt) and configure NPM using the following commands, but you're own information:

```PowerShell
> npm config set init.author.name "Matt McMahon"
> npm config set init.author.email contact@matthewcodes.com
> npm config set init.author.url http://matthewcodes.com
```

You can verify these settings using NPM's corresponding `config get` command.
For example:

```PowerShell
> npm config get init.author.name
Matt McMahon
```

Now let's set similar defaults for Git:

```PowerShell
> git config --global user.name "Matt McMahon"
> git config --global user.email contact@matthewcodes.com
```

To verify Git settings, omit the value from the command.
For example:

```PowerShell
> git config --global user.name
Matt McMahon
```

For more information on Git check chapter [1.6 Getting Started - First-Time GIT Setup][07] in the Git book.



💿
Other Software
===============

I'm using [Windows 10][05], [Visual Studio Code][06], and Window's [Power Shell][07] as my development programs.
Most of my workflow should translate well to any platform and tool chain you'd prefer to use.
Specifically, any console commands that I ask you to type should work as-is in [BASH][08] and Power Shell.

If you're curious, I'm using the following:

1. [Windows 10 Pro][05], v1607
1. [Visual Studio Code][06], v1.21.1
2. [Windows Power Shell][07] (see [Integrated Terminal][09] in the _Visual Studio Docs_)

[0]: ./
[1]: 1.-Going-Git
[2]: 2.-NPMing-Around
[3]: 3.-Testing-1-2-3!
[4]: 4.-Servers-For-Everyone!
[5]: 5.-An-API-Module


[01]: https://nodejs.org/
[02]: test-first
[03]: https://git-scm.org/
[04]: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup
[05]: https://www.microsoft.com/en-us/windows
[06]: https://code.visualstudio.com/
[07]: https://microsoft.com/powershell
[08]: bash
[09]: https://code.visualstudio.com/docs/editor/integrated-terminal
[10]: babel
[11]: npm
