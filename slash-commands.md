GitHub Copilot provides slash commands, but the available commands depend on where Copilot is being used: VS Code, Visual Studio, JetBrains, Xcode, GitHub.com, or Copilot CLI. The quickest way to see the exact commands available is to type `/` inside the Copilot Chat box. ([GitHub Docs][1])

For **VS Code**, the common commands are:

| Command           | Purpose                                            |
| ----------------- | -------------------------------------------------- |
| `/explain`        | Explain the code in the active editor or selection |
| `/fix`            | Find and propose fixes for selected code           |
| `/fixTestFailure` | Diagnose and fix a failing test                    |
| `/tests`          | Generate unit tests for selected code              |
| `/new`            | Create a new project                               |
| `/clear`          | Start a fresh chat session                         |
| `/help`           | Show Copilot help and usage basics                 |

GitHub officially lists these for VS Code. ([GitHub Docs][1])

The `/doc` command mentioned by [AI Engineering Coach](https://github.com/microsoft/AI-Engineering-Coach) is available in some environments, but it is **not currently listed as a standard VS Code slash command** in GitHub’s official cheat sheet. It is listed for:

* **Visual Studio** — `/doc` adds documentation comments.
* **Xcode** — `/doc` generates documentation for the selected symbol. ([GitHub Docs][1])

Therefore, for a VS Code-focused course, I would teach:

```text
/explain
/fix
/fixTestFailure
/tests
/help
/clear
```

For documentation in VS Code, users can simply write a normal prompt:

```text
Add JSDoc documentation to #selection
```

or:

```text
Document the public methods in #file
```

VS Code also supports context variables beginning with `#`, including:

```text
#selection
#file
#function
#class
#project
#sym
#line
```

For example:

```text
/explain #selection
```

```text
/tests #function
```

```text
/fix #file
```

These are especially useful for your course because slash commands describe **the task**, while `#` variables tell Copilot **which code to use as context**. ([GitHub Docs][1])

One correction to the AI Engineering Coach wording: saying “Try `/doc`” without specifying the IDE may confuse VS Code users. For your training material, it would be safer to write:

> Try `/fix` for bugs, `/explain` for understanding code, and `/tests` for test generation. For documentation, ask Copilot to document `#selection` or `#file`.

[1]: https://docs.github.com/en/copilot/reference/chat-cheat-sheet "GitHub Copilot Chat cheat sheet - GitHub Docs"
