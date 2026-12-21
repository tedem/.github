# .github

![.github: one set of rules for all my projects. A document named CONTRIBUTING.md, connected to five projects around it](.github/assets/social-preview.png)

The contributing rules and GitHub templates that all my projects share. They are kept here, in one place: a change made here holds in every project at once.

## What is inside

| File | What it is for |
| --- | --- |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to sign, write a commit message, name a branch, open a pull request and make a release |
| [Pull request template](.github/PULL_REQUEST_TEMPLATE.md) | What a pull request says: why, what changes, and how it was checked |
| [Bug report](.github/ISSUE_TEMPLATE/bug.yml) | The form for something that does not work |
| [Feature request](.github/ISSUE_TEMPLATE/feature.yml) | The form for an idea |

New here? Start with [In short](CONTRIBUTING.md#in-short), the rules in ten lines.

## How it works

GitHub reads a repository named `.github` for every project of its owner. A project without one of these files uses the one from here, with nothing to set up.

A project can have its own:

- Its own `CONTRIBUTING.md` or pull request template takes the place of the one here.
- Its own `.github/ISSUE_TEMPLATE` folder takes the place of both forms, even if it holds only one.

## Checking the rules

[`@tedem/commitlint-plugin-radar`](https://github.com/tedem/commitlint-plugin-radar) checks commit messages against many of these rules, and says how to put a message right.
