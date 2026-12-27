# Homebrew tap for jaala

[jaala](https://jaala.ai/) builds a product knowledge graph from your AI coding sessions. It runs on your own Mac.

This tap installs the jaala app and the `jaala` command with [Homebrew](https://brew.sh/).

## Install

The beta channel:

```sh
brew install --cask samvit-ai-labs/tap/jaala@beta
```

The stable channel, from the first stable release on:

```sh
brew install --cask samvit-ai-labs/tap/jaala
```

Install one of the two. Both install the same app, so they cannot sit side by side.

## What you get

- `jaala.app` in your Applications folder.
- The `jaala` command in your terminal.

```sh
jaala            # open the app
jaala serve      # run jaala with no window
jaala --help     # every command
```

## Needs

- A Mac with Apple silicon.
- macOS 15 or later.

## Updates

jaala updates itself. You do not need `brew upgrade` for it.

## Uninstall

```sh
brew uninstall --cask jaala@beta
```

Your data stays in `~/.jaala`. Delete that folder yourself if you want it gone.

## About this repo

The files under `Casks/` are written by jaala's release process, one commit per release. Each cask names a disk image in [jaala-releases](https://github.com/samvit-ai-labs/jaala-releases) and its sha256. Please do not edit them by hand.
