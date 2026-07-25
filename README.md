# homebrew-tap

Homebrew formulae for [@mberwanger](https://github.com/mberwanger)'s tools.

## Install

Homebrew will not load a formula from a third-party tap until you say you trust
it, so this is two commands rather than one:

```bash
brew trust mberwanger/tap
brew install mberwanger/tap/quartermaster
```

Trusting the tap covers anything added to it later. To trust one formula and
nothing else:

```bash
brew trust --formula mberwanger/tap/quartermaster
```

Trusted entries are recorded in `~/.homebrew/trust.json`. Without one of those
commands the install stops with *"Refusing to load formula ... from untrusted
tap"*, which is Homebrew working as intended rather than anything wrong here.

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