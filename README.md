# SAZO Developer Documentation

Public developer documentation for SAZO partner integrations.

## Available Guides

| Guide | Audience | URL |
|-------|----------|-----|
| [Webhook Integration Guide](./webhook/) | Partners sending events to SAZO via HMAC-signed webhooks | https://sazo-kr.github.io/developers/webhook/ |

## How to Use

1. Read the guide relevant to your integration.
2. The SAZO operations team will deliver per-partner credentials (e.g. `PARTNER_CODE`, `SIGNING_SECRET`) over a secure channel (1Password, GPG-encrypted message, etc.).
3. Substitute the placeholders shown in the guide with the credentials you received.

## Support

- **Onboarding / credentials / rotation**: contact your SAZO integration manager.
- **Suspected security incident** (leaked secret, anomalous traffic): contact SAZO operations immediately.
- **Integration questions**: reach out via the channel agreed during onboarding.

## For SAZO maintainers: publishing a guide

Every guide here is a **published copy**. Its source lives in a private SAZO repository, and a GitHub Actions workflow in that repository copies it here on every change to `main`. GitHub Pages serves this repository's `main` branch as is (no build step, `.nojekyll`).

| Path | Source repository | Workflow |
|------|-------------------|----------|
| `webhook/index.html` | `SAZO-KR/integrator` → `docs/webhook-integration-guide.html` | `.github/workflows/sync-developer-docs.yml` |

**Do not edit published files in this repository.** The next sync overwrites them. Change the source file in the source repository instead. Only this README and repository settings (`.nojekyll`) are edited here directly.

### Adding a guide from another repository

1. **Pick a directory** here that only your repository writes to (for example `catalog/`). The page is served at `https://sazo-kr.github.io/developers/<directory>/`. One source repository per directory, so two repositories never overwrite each other's files.
2. **Grant the secret.** The org secret `DEVELOPERS_DEPLOY_KEY` (SAZO-KR → Settings → Secrets and variables → Actions) is shared by every source repository. Its visibility is *selected repositories*; an org admin adds your repository to that list. Do not create a separate key.
3. **Add the workflow** below to your repository as `.github/workflows/sync-developer-docs.yml`, replacing `SOURCE_FILE` and `TARGET_PATH`.
4. **Run it once by hand** after merging (`gh workflow run sync-developer-docs.yml --ref main`) and check that a commit appeared here and the page renders. A workflow that only runs on change can stay broken unnoticed until the next edit.
5. **Add a row** to the tables above (Available Guides and the path table) in a pull request to this repository.

```yaml
name: Sync developer docs

on:
  push:
    branches: [main]
    paths:
      - 'SOURCE_FILE'          # e.g. docs/catalog-guide.html
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: sync-developer-docs-${{ github.ref }}
  cancel-in-progress: true

jobs:
  sync:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    env:
      SOURCE_FILE: SOURCE_FILE       # path in your repository
      TARGET_PATH: TARGET_PATH       # e.g. catalog/index.html
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0             # needed to find who last changed SOURCE_FILE
          filter: blob:none

      - name: Clone SAZO-KR/developers
        env:
          DEPLOY_KEY: ${{ secrets.DEVELOPERS_DEPLOY_KEY }}
        run: |
          if [ -z "${DEPLOY_KEY}" ]; then
            echo "::error::DEVELOPERS_DEPLOY_KEY is not available to this repository. Ask an org admin to add it to the secret's selected repositories."
            exit 1
          fi
          install -m 700 -d ~/.ssh
          printf '%s\n' "${DEPLOY_KEY}" > ~/.ssh/developers_deploy_key
          chmod 600 ~/.ssh/developers_deploy_key
          # GitHub's published host key (https://api.github.com/meta → ssh_keys). Pinned instead of
          # ssh-keyscan so a spoofed server cannot be trusted on first use.
          echo 'github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl' >> ~/.ssh/known_hosts
          export GIT_SSH_COMMAND="ssh -i ~/.ssh/developers_deploy_key -o IdentitiesOnly=yes -o StrictHostKeyChecking=yes"
          echo "GIT_SSH_COMMAND=${GIT_SSH_COMMAND}" >> "$GITHUB_ENV"
          git clone --depth 1 git@github.com:SAZO-KR/developers.git /tmp/developers

      - name: Commit and push if changed
        run: |
          mkdir -p "/tmp/developers/$(dirname "$TARGET_PATH")"
          cp "$SOURCE_FILE" "/tmp/developers/$TARGET_PATH"
          AUTHOR="$(git log -1 --format='%an <%ae>' -- "$SOURCE_FILE")"
          cd /tmp/developers
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add "$TARGET_PATH"
          if git diff --staged --quiet; then
            echo "Already in sync."
            exit 0
          fi
          # Fixed message: this repository is public, so carry nothing from the private source repository except the author.
          git commit --author="$AUTHOR" -m "docs: update $(dirname "$TARGET_PATH") guide"
          git pull --rebase origin main   # another source repository may have pushed meanwhile
          git push origin main
```

Rules the template follows, and that any change to it should keep:

- **Author = whoever last changed the source file; committer = `github-actions[bot]`.** The commit message carries nothing else from the private repository (no source commit SHA, no trigger details).
- Never put `${{ … }}` expressions inside `run:` scripts that also hold the deploy key; pass values through `env:`.

### Rotating the deploy key

The deploy key only grants write access to this repository and is not tied to a person. To rotate: generate a new ed25519 key pair, add the public half as a write-enabled deploy key here (Settings → Deploy keys), replace the org secret `DEVELOPERS_DEPLOY_KEY` with the private half, run one sync to confirm, then delete the old deploy key.

## Repository

This repository contains only public-facing partner documentation. Implementation code lives in private SAZO repositories.
