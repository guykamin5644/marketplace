# guykamin5644 Claude Code marketplace

A [Claude Code](https://code.claude.com) plugin marketplace with my own plugins. Each plugin bundles one skill.

## Install

In Claude Code:

```
/plugin marketplace add guykamin5644/marketplace
/plugin install explain@guykamin5644
/plugin install pr-body@guykamin5644
/plugin install repitch@guykamin5644
```

## Plugins

| Plugin | Version | Description |
| --- | --- | --- |
| [explain](plugins/explain) | 0.2.0 | Run `/explain:explain` when you're lost: Claude re-explains its last response with context, in [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/). |
| [pr-body](plugins/pr-body) | 0.1.0 | Claude writes or updates PR bodies from a fixed template (context, goal, approach, verification, risk), in ASD-STE100 Simplified Technical English. Triggers automatically, or run `/pr-body:pr-body`. |
| [repitch](plugins/repitch) | 0.1.0 | Run `/repitch:repitch` when you're lost: Claude re-pitches its last response in ASD-STE100 Simplified Technical English. Like `explain`, without the extra context. |

## Adding a plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json` with `name`, `version` (`0.1.0`), `description`, `author`, and `license: "MIT"`.
2. Add the skill at `plugins/<name>/skills/<name>/SKILL.md`, with `name` and `description` frontmatter.
3. Register it in `.claude-plugin/marketplace.json` under `plugins`, with `"source": "./plugins/<name>"`.
4. Add a row to the table above.
5. Validate: `claude plugin validate . --strict && claude plugin validate plugins/<name> --strict`.

## Releasing a change

Bump `version` in the plugin's `plugin.json` (and in the table above). Installed copies only update when the version changes.

## License

[MIT](LICENSE)
