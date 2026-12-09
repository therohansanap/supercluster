# supercluster

A [Claude Code](https://code.claude.com) plugin marketplace. It currently holds one plugin, `dart-lsp`.

## dart-lsp

`dart-lsp` runs the Dart analysis server (`dart language-server`) behind Claude Code's `LSP` tool for `.dart` files. With it, Claude can:

- jump to a symbol's definition (`goToDefinition`)
- find every reference to a symbol (`findReferences`)
- find the implementations of an interface or abstract member (`goToImplementation`)
- get a symbol's type and documentation (`hover`)
- list the symbols in a file (`documentSymbol`) or search for one across the workspace (`workspaceSymbol`)
- trace callers and callees (`prepareCallHierarchy`, `incomingCalls`, `outgoingCalls`)

Claude Code also reports the analyzer's errors and warnings after each edit to a `.dart` file, without Claude asking.

Unlike grep, these lookups resolve the actual symbol. So "who calls this" does not return members that only share the name, and it does not miss calls made through an interface.

### Requirements

- `dart` on your `PATH` when Claude Code starts. The plugin runs whichever `dart` it finds there.
  - With a standalone Dart SDK, that is its `bin/dart`.
  - With Flutter, the SDK ships `dart` in `flutter/bin`.
  - With a version manager such as fvm, put the pinned SDK's `bin` on `PATH`. The plugin runs `dart`, not `fvm dart`.
- Resolved packages. Run `dart pub get` (or `flutter pub get`) in the project first. Without it, the analyzer can't resolve `package:` imports, so lookups into dependencies fail and every edit reports unresolved imports.
- A local Claude Code session. Claude Code doesn't start plugin language servers in [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md).

Tested with Dart 3.14.0 and Claude Code 2.1.340.

### Install

For yourself, in every project on this machine:

```bash
claude plugin marketplace add therohansanap/supercluster
claude plugin install dart-lsp@supercluster
```

`claude plugin install` uses user scope unless you pass `--scope`. Inside a session, the same two steps are `/plugin marketplace add therohansanap/supercluster` and `/plugin install dart-lsp@supercluster`; the second opens a panel where you choose the scope. Then start a new session or run `/reload-plugins`.

To check that it works:

- In a session, `/plugin` lists `dart-lsp` under **Installed**, with nothing under **Errors**.
- Ask Claude to find the references to a class in one of your `.dart` files. The transcript should show an `LSP` call.

#### Scopes

| Scope | Command | Who gets it | Enabled in |
| :- | :- | :- | :- |
| User | `--scope user` (default) | You, in every project on this machine | `~/.claude/settings.json` |
| Project | `--scope project` | Everyone who works in the repository, once each of them installs it | `.claude/settings.json`, which you commit |
| Local | `--scope local` | You, in this repository only | `.claude/settings.local.json` |

### Share it with everyone on a repository

Commit this to the repository's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "supercluster": {
      "source": { "source": "github", "repo": "therohansanap/supercluster" }
    }
  },
  "enabledPlugins": {
    "dart-lsp@supercluster": true
  }
}
```

To produce that file, run these from the repository root and commit `.claude/settings.json`:

```bash
claude plugin marketplace add therohansanap/supercluster --scope project
claude plugin install dart-lsp@supercluster --scope project
```

The first command writes `extraKnownMarketplaces`, the second `enabledPlugins`.

Committing the file turns the plugin on but does not download it. In the [Claude Code docs](https://code.claude.com/docs/en/plugins/install.md#choose-an-install-scope)' words, "Each collaborator also runs `claude plugin install <name>@<marketplace> --scope project` once per clone". Claude Code only honours a repository's `extraKnownMarketplaces` after you accept the workspace trust dialog for that folder ([settings reference](https://code.claude.com/docs/en/settings-reference.md)). So a collaborator who has never added this marketplace runs both commands, once per clone, from the repository root:

```bash
claude plugin marketplace add therohansanap/supercluster   # skip if already added
claude plugin install dart-lsp@supercluster --scope project
```

The install is recorded for that folder. Worktrees of the same repository share it ([worktrees docs](https://code.claude.com/docs/en/worktrees.md#what-worktrees-share-with-the-main-checkout)). Git submodules are the exception; see [Troubleshooting](#troubleshooting).

### Get agents to use it

Having the tool available doesn't mean Claude reaches for it before grep. To point agents at it, add something like this to the repository's `CLAUDE.md` or `AGENTS.md`:

```markdown
## Dart Code Navigation

A Dart language server is available through the `LSP` tool. If `LSP` is listed as a deferred
tool, load it once with `ToolSearch` (`select:LSP`) at the start of any task that reads or
changes Dart code.

- Use `LSP` before grep for: go to definition, find references (who calls or overrides this),
  go to implementation, the type of an expression (hover), and call hierarchy.
- Before changing a public member's signature or behaviour, find its references with `LSP`
  and check every caller.
- Use grep for text and string searches, generated code and non-Dart files, and when `LSP`
  is unavailable or returns nothing.
```

Two details matter:

- **Deferred tool.** When [tool search](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search) is on, the session may list `LSP` by name only. The model then has to load it with `ToolSearch` before the first call, which is why the snippet says so.
- **Subagents.** A custom subagent whose frontmatter has an explicit `tools:` list only gets the tools listed. Add `LSP, ToolSearch` to it, for example `tools: Read, Grep, Glob, Bash, LSP, ToolSearch`. A subagent without a `tools:` list inherits the session's tools. Either way, a subagent's `LSP` calls only work when its parent session loaded the plugin.

### Headless runs

For a `claude -p` run in a folder where the plugin is enabled but not installed, set `CLAUDE_CODE_SYNC_PLUGIN_INSTALL=1`. Claude Code then loads the plugin for that run without an install record. This needs the `supercluster` marketplace already added on that machine; on CI, run `claude plugin marketplace add therohansanap/supercluster` first. You can set the variable in the shell, or in the `env` block of a settings file:

```json
{ "env": { "CLAUDE_CODE_SYNC_PLUGIN_INSTALL": "1" } }
```

The variable applies only to non-interactive `-p` runs ([env vars](https://code.claude.com/docs/en/env-vars.md)). In an interactive session, the docs give `/reload-plugins` as the way to load such a plugin for the current session ([loading plugins](https://code.claude.com/docs/en/plugins/loading.md)).

### Configuration

The plugin ships this `.lsp.json`:

```json
{
  "dart": {
    "command": "dart",
    "args": ["language-server", "--client-id", "claude-code"],
    "extensionToLanguage": { ".dart": "dart" },
    "initializationOptions": { "onlyAnalyzeProjectsWithOpenFiles": true },
    "startupTimeout": 300000
  }
}
```

- **`command` and `args`** start the analysis server in LSP mode. `--client-id` tells the server which client it is talking to.
- **`extensionToLanguage`** sends `.dart` files to this server as language `dart`.
- **`onlyAnalyzeProjectsWithOpenFiles: true`** makes the server ignore workspace folders and analyze only the projects of the files Claude has touched. For each such file, the server finds its project root and analyzes that whole project; a file with no `pubspec.yaml` above it is analyzed on its own. The [Dart analysis server docs](https://github.com/dart-lang/sdk/blob/main/pkg/analysis_server/tool/lsp_spec/README.md) say this "allows opening large folders without causing them to be completely analyzed", which matters in monorepos. The flip side is that a workspace-wide lookup such as `workspaceSymbol` may miss projects that haven't had a file opened yet.
- **`startupTimeout: 300000`**: if the server hasn't answered the initialize request within 5 minutes, Claude Code stops it and retries on the next request, up to three times by default ([`lspServers` reference](https://code.claude.com/docs/en/plugins/manifest-reference.md#lspservers)). 5 minutes leaves room for a first analysis of a large project. If the server needs even longer, the docs recommend leaving `startupTimeout` unset and raising `requestTimeout` instead ([Configure a slow language server](https://code.claude.com/docs/en/plugins/components.md#configure-a-slow-language-server)).

### Troubleshooting

**`No LSP server available for file type: .dart`.** The plugin isn't loaded in this session. In the session, run `/plugin` and check the **Installed** and **Errors** tabs. From a shell, `claude plugin list --json` shows a `projectPath` for each project-scope install; check that one matches the folder you started Claude Code in.

**`Plugin "dart-lsp" is enabled in project settings but isn't installed`.** The repository enables the plugin, but there's no install for this folder. Run `claude plugin install dart-lsp@supercluster --scope project` here, or install at user scope.

**Worktrees of a git submodule.** If the repository is a submodule of another repository, its linked worktrees don't get the main checkout's project-scope install. They also don't share its workspace trust: Claude Code keys their trust on `<superproject>/.git/modules/<name>`, so committed `permissions.allow` rules don't apply there until you accept the trust dialog in a worktree session. This is a Claude Code bug: [anthropics/claude-code#115726](https://github.com/anthropics/claude-code/issues/115726). Until it's fixed, any of these works:

- Run `claude plugin install dart-lsp@supercluster --scope project` inside the worktree.
- Install at user scope.
- Start the session from the submodule checkout with `claude -w <name>`. This only fixes that one session; a later session started inside the worktree has the same problem.
- For `-p` runs, set `CLAUDE_CODE_SYNC_PLUGIN_INSTALL=1`.

**Session started in a subdirectory.** A project-scope plugin didn't load when the session started in a subfolder of the repository, such as `lib/`, rather than at its root. Start Claude Code at the repository root, or install at user scope.

**`Language servers are off in this session: it is restricted or its folder isn't trusted`.** Claude Code doesn't run language servers in a folder you haven't trusted, because they can run the folder's code. Start `claude` interactively in the repository once and accept the trust dialog, then start a new session.

**`Language servers don't open files in Claude's own folders, such as the scratchpad`.** Claude Code refuses LSP calls on files in its own working folders. Use the tool on files in your project.

**`Executable not found in $PATH: "dart"`, or the server never starts.** The `/plugin` **Errors** tab and `claude --debug` show why the server failed to start ([troubleshooting](https://code.claude.com/docs/en/plugins/troubleshooting.md)). Check that `dart --version` works in the shell you launch Claude Code from. The plugin starts whatever `dart` is on that shell's `PATH`. Fix `PATH`, then start a new session.
