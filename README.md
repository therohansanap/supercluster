# supercluster

A [Claude Code](https://code.claude.com) plugin marketplace.

## Plugins

| Plugin | What it does |
| :- | :- |
| [`dart-lsp`](plugins/dart-lsp/README.md) | Runs the Dart analysis server behind Claude Code's `LSP` tool: definitions, references, implementations, types and call hierarchy for `.dart` files, plus diagnostics after each edit. |

## Use it

Add the marketplace once, then install a plugin by name:

```bash
claude plugin marketplace add therohansanap/supercluster
claude plugin install dart-lsp@supercluster
```

In a Claude Code session, the same steps are `/plugin marketplace add therohansanap/supercluster` and `/plugin install dart-lsp@supercluster`. Each plugin's README covers its requirements, install scopes and troubleshooting.

Check what a plugin includes before installing it: plugins can run code on your machine.
