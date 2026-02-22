# VS Code Extension Release Template (GitHub Actions)

This template provides automated versioning and publishing for VS Code-compatible extensions (including forks) to:

- Visual Studio Marketplace
- Open VSX Registry

It includes:

- `.github/workflows/bump-version.yml` for manual semantic version bumps
- `.github/workflows/release.yml` for packaging and publishing VSIX artifacts
- `.github/dependabot.yml` for weekly GitHub Actions updates

## What Happens

1. Run **Bump Version** manually and choose `patch`, `minor`, or `major`.
2. The workflow updates `package.json` version and commits it.
3. It creates a GitHub release/tag like `v1.2.3`.
4. The release workflow packages your extension once (`.vsix`).
5. The same VSIX is published to both registries in parallel.

## Prerequisites

Your repository should include at least:

- `package.json` (valid VS Code extension manifest fields)
- lockfile for your package manager (for this template: `pnpm-lock.yaml`)

Your extension must be already prepared for publishing to both marketplaces.

## Required Repository Secrets

Add these in GitHub: `Settings` -> `Secrets and variables` -> `Actions`.

- `VS_MARKETPLACE_TOKEN`: Personal Access Token for Visual Studio Marketplace (`vsce` publish token)
- `OPEN_VSX_TOKEN`: Personal Access Token for Open VSX

Without these, the publish jobs fail early by design.

## Step-by-Step Setup For a Fork/New Extension

1. Copy this template into your extension repository.
2. Ensure `package.json` has the correct extension metadata (`name`, `publisher`, `engines.vscode`, etc.).
3. Ensure dependencies install with `pnpm install --frozen-lockfile`.
4. Add `VS_MARKETPLACE_TOKEN` and `OPEN_VSX_TOKEN` secrets.
5. Push to your default branch.
6. In GitHub Actions, run **Bump Version** and choose the bump type.
7. Verify **Release & Publish Extension** succeeds for both publish jobs.

## Workflows

### `Bump Version` (`.github/workflows/bump-version.yml`)

- Trigger: `workflow_dispatch` only (manual run)
- Inputs: `patch | minor | major`
- Actions:
  - bumps `package.json` version via `npm version --no-git-tag-version`
  - commits version update
  - creates GitHub release/tag `vX.Y.Z`
  - explicitly triggers `Release & Publish Extension` on that tag

### `Release & Publish Extension` (`.github/workflows/release.yml`)

- Triggers:
  - GitHub release published
  - push of `v*` tags
  - manual dispatch
- Flow:
  - resolves version from tag
  - updates `package.json` version to match tag
  - installs dependencies
  - packages a `.vsix`
  - uploads artifact
  - publishes same artifact to both marketplaces

## Template-Safety Notes

- VSIX filename is auto-detected after packaging, so forks do not need to hardcode extension names.
- Version format is validated as `MAJOR.MINOR.PATCH` in both workflows.
- Publish jobs skip duplicates to make re-runs safer.

## Troubleshooting

- `No changes to commit` during version bump:
  - current version may already match the requested bump result, or `package.json` is missing.
- `secret is not set` errors:
  - add missing `VS_MARKETPLACE_TOKEN` / `OPEN_VSX_TOKEN`.
- VSIX upload/publish failures:
  - ensure package command generates a `.vsix` and extension manifest is valid.

## Verified References

- GitHub Actions workflow triggers (`workflow_dispatch`, `release`, `push tags`): https://docs.github.com/actions/using-workflows/events-that-trigger-workflows
- `GITHUB_TOKEN` permissions and behavior: https://docs.github.com/actions/security-guides/automatic-token-authentication
- `gh release create` command: https://cli.github.com/manual/gh_release_create
- VS Code extension publishing (`vsce`): https://code.visualstudio.com/api/working-with-extensions/publishing-extension
- Open VSX publishing with `ovsx`: https://github.com/eclipse/openvsx/wiki/Publishing-Extensions

