# .github

![.github: one set of rules for all my projects. A document named CONTRIBUTING.md, connected to five projects around it](.github/assets/social-preview.png)

The contributing rules and GitHub templates that all my projects share. They're kept here, in one place: A change made here holds in every project at once.

## What is inside

| File | What it is for |
| --- | --- |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to sign, write a commit message, choose its type, name a branch, open a pull request, and make a release, with one writing style for all of it |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability privately, and which versions get fixes |
| [Pull request template](.github/PULL_REQUEST_TEMPLATE.md) | What a pull request says: why, what changes, and how it was checked |
| [Bug report](.github/ISSUE_TEMPLATE/bug.yml) | The form for something that doesn't work |
| [Feature request](.github/ISSUE_TEMPLATE/feature.yml) | The form for an idea |

New here? Start with [In short](CONTRIBUTING.md#in-short), the rules in 10 lines.

## How it works

GitHub reads a repository named `.github` for every project of its owner. A project without one of these files uses the one from here, with nothing to set up.

A project can have its own:

- Its own `CONTRIBUTING.md`, `SECURITY.md`, or pull request template takes the place of the one here. A `CONTRIBUTING.md` of its own starts with a [link to these rules](CONTRIBUTING.md#11-when-these-rules-change), so that they still hold.
- Its own `.github/ISSUE_TEMPLATE` folder takes the place of both forms, even if it holds only one, or only a `config.yml`.

A license isn't shared: Each project needs its own `LICENSE`.

## Checking the rules

[Solo](https://github.com/tedem/solo) checks commit messages and texts against many of these rules, and says how to put them right.
