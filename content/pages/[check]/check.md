---
title: lima check
description: Check the front matter of your Markdown files as Lima reads it, from the command line or in GitHub Actions, without changing your files or your parser.
urlPath: /check/
template: doc
type: page
---

`lima check` reads the front matter of Markdown files as Lima does and reports what Lima rejects and what it reads differently from what you likely meant: `True`, which Lima does not take for a boolean, or `1.10`, which is the number `1.1`. Each finding names its file, line and column, a rule id and a hint. Your files stay as they are, and so does the parser that reads them.

## Run it

Give it files and directories. A directory is walked for `.md`, `.markdown` and `.mdx` files; a file is checked whatever its extension.

```sh
npx @limaformat/cli check docs README.md
```

```
docs/page.md:4:8: warning UNSUPPORTED_YAML unsupported YAML scalar: "True". Quote the value or use Lima's spelling
docs/page.md:3:10: warning lint/float-spelling 1.10 reads as the number 1.1. Quote the value if its spelling matters: "1.10"
```

Errors are what Lima refuses; warnings are what it reads, but likely not as meant. Warnings are advisory: the exit status is `0` without an error, `1` with one, or with a warning under `--fail-on-warnings`, and `2` for a check that could not finish. `--format json` writes one versioned object for other tools.

## In GitHub Actions

Add the action after the step that checks out the repository, at the tag of a release, as shown above. GitHub shows each finding as an annotation at its line. The action installs nothing and runs on the runner's own Node.js; inputs choose the paths, the profile and `fail-on-warnings`. Dependabot moves the tag to the next release.

## Agent skills

A file named `SKILL.md` is also checked against the front matter rules of the [Agent Skills specification](https://agentskills.io/specification), under rule ids that start with `skills/`: it has front matter, `name` and `description` are there, the `name` is that of its directory, the optional fields have their types, and a field the specification does not name is a warning. `--profile` turns the profile on for every file or off for all.

## Where the front matter ends

The front matter is the text between two lines of `---` at the start of a file, as Lima's companion specification of the fences says, also after a byte order mark and with Windows line breaks. A file without front matter has no finding, except a `SKILL.md`, which needs it.
