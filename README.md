# gh-wiki-gen

GitHub CLI extension to bootstrap [wiki-gen-action](https://github.com/HanSur94/wiki-gen-action) — auto-generate wiki documentation using Claude API.

## Install

```bash
gh extension install HanSur94/gh-wiki-gen
```

## Usage

### `init` — Set up the docs workflow and secrets

```bash
gh wiki-gen init
```

### `status` — Show recent docs workflow runs

```bash
gh wiki-gen status
```

### `run` — Trigger the docs workflow

```bash
gh wiki-gen run
```

### `dry-run` — Trigger a dry run (no wiki push)

```bash
gh wiki-gen dry-run
```

All commands accept `--repo <owner/repo>` to target a different repository:

```bash
gh wiki-gen status --repo myorg/myrepo
```

## Init Options

| Flag | Description | Example |
|------|-------------|---------|
| `--model <model>` | AI model to use | `--model claude-sonnet-4-20250514` |
| `--push-strategy <strategy>` | When to run docs (e.g. after CI) | `--push-strategy after-ci` |
| `--auto-merge <bool>` | Auto-merge wiki PRs | `--auto-merge true` |
| `--repo <owner/repo>` | Target repository | `--repo myorg/myrepo` |
| `--config` | Also create a starter `.github/docs-config.yml` | |

```bash
# Initialize with a specific model and starter config
gh wiki-gen init --model claude-sonnet-4-20250514 --config

# Initialize for a different repo with auto-merge enabled
gh wiki-gen init --repo myorg/myrepo --auto-merge true
```

## What `init` Does

1. **Creates workflow** — writes `.github/workflows/docs.yml` using the built-in template, configured for your default branch.
2. **Detects branch and CI** — reads the repo's default branch and wires up `needs: [build]` when `--push-strategy after-ci` is used.
3. **Prompts for secrets** — interactively asks whether to set `ANTHROPIC_API_KEY` and `WIKI_PAT` via `gh secret set`.
4. **Optionally creates config** — when `--config` is passed, copies a starter `.github/docs-config.yml` with all available options commented out.

## License

MIT
