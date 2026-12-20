# claude-plugins

A Claude plugin marketplace for the apps at kondaurov.dev and the author's open-source tools.

| Plugin              | What it does                                                                                                   |
| ------------------- | -------------------------------------------------------------------------------------------------------------- |
| [`career`](career/) | Fill your Career profile by talking, see your saved vacancies against it, have a resume written for one of them |
| [`simdeck`](simdeck/) | Live web pages gone through in a real browser driven by simdeck; Claude Code on a Mac with simdeck installed |

## Add it

**Claude Code**

```sh
claude plugin marketplace add kondaurovDev/claude-plugins
claude plugin install career@kondaurov
claude plugin install simdeck@kondaurov
```

**claude.ai**: Customize → Plugins → Add → Add marketplace, `kondaurovDev/claude-plugins`;
«Sync automatically» keeps the plugins current.

career's folder is published here from its app's repository: changes to it are made there,
not here. simdeck's is made here; for its commands it sends Claude to simdeck's own help.

## License

MIT — see [LICENSE](LICENSE).
