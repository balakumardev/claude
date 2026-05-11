# balakumar — Claude Code plugins

My personal [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) plugin marketplace.

## Add this marketplace

From inside Claude Code:

```text
/plugin marketplace add balakumardev/claude
```

Then browse and install plugins with:

```text
/plugin install <name>@balakumar
```

## Plugins

### [claude-code-goal](https://github.com/balakumardev/claude-code-goal)

Persistent `/goal` command for Claude Code. Holds a long-running objective across turns, auto-continues via a Stop hook, and gates completion behind a configurable audit — by default an adversarial second Claude session that has to prove the objective was actually met.

```text
/plugin install claude-code-goal@balakumar
```

Read more in the plugin's [README](https://github.com/balakumardev/claude-code-goal).

## Updating

```text
/plugin marketplace update balakumar
```

## Adding a new plugin

1. Publish the plugin in its own repo with a `.claude-plugin/plugin.json` manifest.
2. Add an entry to `.claude-plugin/marketplace.json` in this repo.
3. Push. Users pick it up via `/plugin marketplace update balakumar`.

## License

This marketplace metadata is MIT. Individual plugins carry their own license; follow the link to each plugin's repo for details.
