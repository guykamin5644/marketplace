# guykamin5644 Claude Code marketplace

A [Claude Code](https://code.claude.com) plugin marketplace with my own plugins. Each plugin bundles one skill.

## Install

In Claude Code:

```
/plugin marketplace add guykamin5644/marketplace
/plugin install <plugin-name>@guykamin5644
```

## Plugins

| Plugin | Version | Description |
| --- | --- | --- |
| [explain](plugins/explain) | 0.2.0 | Run `/explain:explain` when you're lost: Claude re-explains its last response with context, in [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/). |
| [pr-body](plugins/pr-body) | 0.1.0 | Claude writes or updates PR bodies from a fixed template (context, goal, approach, verification, risk), in ASD-STE100 Simplified Technical English. Triggers automatically, or run `/pr-body:pr-body`. |
| [repitch](plugins/repitch) | 0.1.0 | Run `/repitch:repitch` when you're lost: Claude re-pitches its last response in ASD-STE100 Simplified Technical English. Like `explain`, without the extra context. |

## License

[MIT](LICENSE)
