# Git

### Submitting an Issue
Before you submit an issue, please search the issue tracker, maybe an issue for your problem already exists and the discussion might inform you of workarounds readily available.

### Commit messages
Each commit message consists of a **header**, a **body** and a **footer**:
```
<type>(<scope>): <description>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
- The header has a special format that includes a type, a scope and a short description.
- The body should include the motivation for the change and contrast this with previous behavior.
- The footer should contain a reference to an issue if any.

Make sure to sign-off on your commits as your work using the option ```-–signoff```


### Commit Example
```
refactor(backend): Refactored main.go and documented code

The logic in the Controller was improved via the Command Design Pattern 

#1, #2, #3 

Signed-off-by: Random J Developer <random@developer.example.org>
```

If you're using the command line, you can add additional "-m" options, in order to create a space between header, body and footer:
```console
$ git commit -m "refactor(backend): Refactored main.go and documented code" -m "The logic in the Controller was improved via the Command Design Pattern " -m "#1, #2, #3" --signoff
```

### Commit Types
- **build:** Changes that affect the build system or external dependencies
- **docs:** Documentation only changes
- **fix:** a bug fix in our codebase
- **feat:** introduction of a new feature to our codebase
- **refactor:** A code change that neither fixes a bug nor adds a feature
- **test:** Adding missing tests or correcting existing tests
- **perf:** A code change that improves performance

### Branches

When opening a new branch, please use the following notation: 

```
feat/xd-<issue-number>
```

Example: ```feat/xd-14```

### Further information
For further information, please read the <a href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits Specification</a> and [Angular guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)

# TypeScript