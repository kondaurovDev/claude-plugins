# claude-plugins

A Claude plugin marketplace for the apps at kondaurov.dev.

| Plugin              | What it does                                                                                                   |
| ------------------- | -------------------------------------------------------------------------------------------------------------- |
| [`career`](career/) | Fill your Career profile by talking, see your saved vacancies against it, have a resume written for one of them |

## Add it

**Claude Code**

```sh
claude plugin marketplace add kondaurovDev/claude-plugins
claude plugin install career@kondaurov
```

**claude.ai**: Customize → Plugins → Add → Add marketplace, `kondaurovDev/claude-plugins`;
«Sync automatically» keeps the plugins current.

Each plugin's folder is published from its app's own repository: changes are made there,
not here.

## License

MIT — see [LICENSE](LICENSE).
