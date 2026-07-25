# homebrew-tap

Homebrew formulae for [@mberwanger](https://github.com/mberwanger)'s tools.

## Install

```bash
brew tap mberwanger/tap
brew install quartermaster
```

Or in one step, without tapping first:

```bash
brew install mberwanger/tap/quartermaster
```

## What is here

| Formula | Command | What it does |
|---|---|---|
| `quartermaster` | `qm` | Keeps the knowledge your coding agents read in sync across repositories |

[Quartermaster](https://github.com/mberwanger/quartermaster) pulls a versioned
knowledge bundle and writes it out in the shape each agent tool expects, so rules,
skills, and agent definitions are maintained in one place and each repository
declares which parts it wants.

Shell completions for bash, zsh, and fish install with the formula.

## Upgrading

```bash
brew update && brew upgrade quartermaster
```

## A note for contributors

**The formulae here are generated. Do not edit them by hand.**

Each one is written by [GoReleaser](https://goreleaser.com) when its project cuts
a release, and pushed here by a GitHub App scoped to this repository alone. An
edit made here survives until the next release and then disappears, which is a
confusing way to lose a change.

To fix something in a formula, change the `brews` block in the source project's
`.goreleaser.yaml` and cut a release.