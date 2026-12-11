# Development & Release Guide

## Local Development

This repository includes a Magento 2.4 dev container under `.devcontainer/` (PHP 8.3-FPM, Nginx, MariaDB 10.6, OpenSearch 2.19, Composer, PHPCS with Magento Coding Standard, PHPStan, and PHPUnit).

### Prerequisites

Adobe Commerce Marketplace keys are required to download Magento during the first build:

```bash
export MAGENTO_PUBLIC_KEY="<your-public-key>"
export MAGENTO_PRIVATE_KEY="<your-private-key>"
```

Alternatively, copy `.devcontainer/.env.example` to `.devcontainer/.env` and fill in your credentials.

On Linux hosts, OpenSearch requires:

```bash
sudo sysctl -w vm.max_map_count=262144
```

### First-Time Setup

1. Open the repository in VS Code and run **Dev Containers: Reopen in Container** (or run `docker compose up -d --build` inside `.devcontainer/`).
2. Bootstrap Magento inside the `app` container:

```bash
.devcontainer/scripts/bootstrap-magento.sh
```

Default endpoints and credentials:

- Storefront: `http://localhost:8080/`
- Admin: `http://localhost:8080/admin` (`admin` / `Admin123!Admin123!`)
- OpenSearch: `http://localhost:9200/`

### Daily Workflow

After editing module files, sync the module into Magento and run setup upgrade:

```bash
.devcontainer/scripts/install-module.sh
```

Useful Magento CLI commands (run from `/var/www/magento`):

```bash
php bin/magento cache:flush
php bin/magento setup:di:compile
php bin/magento indexer:reindex
```

Optional helper scripts in `.devcontainer/scripts/`:

- `disable-2fa.sh` — disable admin 2FA for local testing
- `install-sampledata.sh` — install Magento sample data
- `set-admin-session-timeout.sh` — extend admin session lifetime

## Code Quality & CI

Every push and pull request runs `.github/workflows/ci.yml`:

- **M2 PHPStan** — static analysis for `imagekit/imagekit-magento` on PHP 8.3
- **M2 Coding Standard** — `phpcs --severity=9 --standard=Magento2 --ignore=*/vendor/* .`
- **M2 Zip Package** — builds the `imagekit_imagekit-magento` package artifact (excluding `.git`, `.github`, and `.devcontainer`)

Run coding standard checks locally inside the dev container:

```bash
phpcs --severity=9 --standard=Magento2 --ignore=*/vendor/* .
```

## Release Process

Releases are automated with [Release Please](https://github.com/googleapis/release-please) via `.github/workflows/release-please.yml` and `release-please-config.json`.

### 1. Merge Changes with Conventional Commits

Merge PRs into `master` using [Conventional Commits](https://www.conventionalcommits.org/):

- `fix: ...` — patch release (e.g. `1.5.0` → `1.5.1`)
- `feat: ...` — minor release (e.g. `1.5.0` → `1.6.0`)
- `feat!: ...` or `BREAKING CHANGE:` — major release (e.g. `1.5.0` → `2.0.0`)
- `chore:`, `docs:`, `ci:` — no release bump on their own

Ensure all CI checks pass before merging.

### 2. Review the Release Please PR

When commits land on `master`, `release-please` automatically opens or updates a release PR (`release-please--branches--master`) that:

- Updates `version` in `composer.json` and `.release-please-manifest.json`
- Updates `CHANGELOG.md`

On that release PR, `.github/workflows/update-module-versions.yml` also runs automatically:

- If `etc/db_schema.xml` changed since `master`, it updates `setup_version` and `schema_version` in `etc/module.xml`.
- If `Setup/Patch/Data/` changed, it updates `setup_version` in `etc/module.xml`.
- Otherwise, `etc/module.xml` is left unchanged.

### 3. Merge the Release PR

Once the release PR checks pass and the changelog looks right, merge it into `master`. The `release-please` workflow then automatically:

1. Creates the Git tag (`<version>`, e.g. `1.5.1`) and GitHub Release.
2. Packages `imagekit_imagekit-magento.zip` (excluding `.git`, `.github`, and `.devcontainer`).
3. Uploads `imagekit_imagekit-magento.zip` to the GitHub Release assets.

### 4. Post-Release Distribution

- **Packagist:** Verify the new version appears on [Packagist](https://packagist.org/packages/imagekit/imagekit-magento) (synced from the Git tag).
- **Adobe Commerce / Magento Marketplace:** Download `imagekit_imagekit-magento.zip` from the GitHub Release and submit the new version in the Magento Marketplace developer portal.
