# plugins

A personal marketplace of Claude Code plugins. It is a local plugin marketplace: point Claude Code
at this directory once, then install the plugins listed in `.claude-plugin/marketplace.json`.
Everything here is plain text and lives in git, so it is portable and easy to review.

## Plugins

| Plugin | What it does |
|--------|--------------|
| `tmux` | tmux helper skills, e.g. opening a file in neovim in a new split pane. |

## Layout

```
plugins/
  .claude-plugin/marketplace.json   marketplace manifest (name, version, plugin list)
  .githooks/pre-commit              auto-increments plugin/marketplace versions on commit
  <plugin>/                         one directory per plugin
    .claude-plugin/plugin.json      plugin manifest (name, version, description)
    ...                             the plugin's skills, docs, and files
```

A plugin cannot sit at the marketplace root, so each one lives in its own subdirectory and is
referenced from `marketplace.json`.

## Install a plugin in Claude Code

```
/plugin marketplace add /Users/zcarrico/github/plugins
/plugin install <plugin>@plugins
```

To pick up later changes, refresh the marketplace and restart Claude Code (or `/reload-plugins`):

```
/plugin marketplace update plugins
```

## Versioning (automatic)

Claude Code caches an installed plugin by its `plugin.json` version. If the version does not
change, `/plugin marketplace update` will not rebuild the cache, so edits appear to have no
effect. To avoid that, a committed pre-commit hook keeps versions moving:

- Editing an existing plugin's files patch-bumps that plugin's `plugin.json` version
  (`0.1.0` to `0.1.1`). This is what invalidates the cache so an update reloads the plugin.
- Adding a new plugin minor-bumps the marketplace `version` in `marketplace.json`
  (`0.1.0` to `0.2.0`), once per new plugin. The new plugin keeps its own authored version.

The hook re-stages whatever it changes, so the bump lands in the same commit.

### Enable the hook

`core.hooksPath` is local git config and is not committed, so turn the hook on once per clone:

```
git config core.hooksPath .githooks
```

## Add a new plugin

1. Create `<plugin>/.claude-plugin/plugin.json` with a `name`, `version`, and `description`.
2. Add the plugin's files (skills, docs, examples).
3. Add an entry for it to the `plugins` array in `.claude-plugin/marketplace.json`.
4. Commit. The hook minor-bumps the marketplace version automatically.
