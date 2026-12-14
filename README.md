# UCEAP Claude Marketplace

A Claude Code plugin marketplace with the `uceap` plugin: skills that support the routine practices of UCEAP software engineering. The skills live in [`uceap/skills`](uceap/skills).

## Installing the plugin

```bash
claude plugin marketplace add UCEAP/claude
claude plugin install uceap
```

The devcontainer runs these for you.

## Development

Open this repository in its devcontainer (locally in VS Code, or in GitHub Codespaces).

### GitHub CLI Authentication

The local devcontainer does not read a `GH_TOKEN` from your host. Log `gh` in once, inside the container:

```bash
gh auth login -p https -s project
```

`gh` and anything that calls it need this login, including skills that open pull requests or read issues. git keeps working in VS Code without it, through the editor's forwarded credentials. Codespaces needs no login, because it sets `GITHUB_TOKEN` itself.

The login is kept in a Docker volume (`claude-gh-config`, mounted at `~/.config/gh`), so it survives container rebuilds. To log out completely, run `gh auth logout`, or stop the devcontainer and `docker volume rm claude-gh-config`.
