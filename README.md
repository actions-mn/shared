# Shared Workflows for actions-mn

This repository contains reusable GitHub Actions workflows shared across all [actions-mn](https://github.com/actions-mn) GitHub Actions.

## Overview

The actions-mn organization provides GitHub Actions for working with [Metanorma](https://www.metanorma.org/), a suite of tools for authoring standards documents. To ensure consistency and reduce duplication, this repository provides reusable workflows that can be called from any action in the organization.

## Available Workflows

### lint-test.yml

Reusable workflow for building, linting, and testing Node.js-based GitHub Actions.

**What it does:**
1. Checks out the repository
2. Sets up Node.js
3. Installs dependencies with `npm ci`
4. Builds the action with `npm run build`
5. Checks code formatting with `npm run format-check`
6. (Optionally) Runs linting with `npm run lint`
7. Runs unit tests with `npm test`
8. Verifies `dist/` integrity (no uncommitted changes after build)

**Usage:**
```yaml
name: test

on:
  push:
    branches: [main]
  pull_request:

jobs:
  lint-test:
    uses: actions-mn/shared/.github/workflows/lint-test.yml@main
```

**With optional linting:**
```yaml
jobs:
  lint-test:
    uses: actions-mn/shared/.github/workflows/lint-test.yml@main
    with:
      run-lint: true
```

**Inputs:**

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `node-version` | Node.js version to use | No | `24.x` |
| `run-lint` | Whether to run `npm run lint` | No | `false` |

### check-dist.yml

Reusable workflow for verifying the `dist/` directory is up to date with the source code.

**What it does:**
1. Checks out the repository
2. Sets up Node.js
3. Installs dependencies with `npm ci`
4. Rebuilds with `npm run build`
5. Compares the rebuilt `dist/` with the committed version
6. If different, fails and uploads the expected `dist/` as an artifact

**Usage:**
```yaml
name: Check dist

on:
  push:
    branches: [main]
    paths_ignore:
      - '**.md'
  pull_request:
    paths_ignore:
      - '**.md'
  workflow_dispatch:

jobs:
  check-dist:
    uses: actions-mn/shared/.github/workflows/check-dist.yml@main
```

**Inputs:**

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `node-version` | Node.js version to use | No | `24.x` |

### release.yml

Reusable workflow for releasing new versions of GitHub Actions. Handles version bumping, building, tagging, updating the `v1` major tag, and GitHub releases.

**Version policy:** actions-mn actions always stay on the `v1` major tag so consumers using `@v1` receive every update. Versions outside the `1.x.y` line are rejected, and the `major` bump keyword is not accepted.

**What it does:**
1. Checks out the repository
2. Sets up Node.js
3. Installs dependencies
4. Computes and validates the next version (must be `1.x.y`; `major` is rejected)
5. Updates `package.json` and `package-lock.json` version
6. Builds the action
7. Runs tests
8. Commits `package.json`, `package-lock.json` and `dist/` changes
9. Creates and pushes the version tag (`v1.x.y`)
10. Moves the `v1` major tag to the new version tag
11. Updates main: pushes directly only when `direct_push: true` succeeds, otherwise pushes a `release/v1.x.y` branch and opens a release pull request (protected main requires a PR or a bypass actor)
12. Creates GitHub Release (optional)

The version tag, `v1` major tag and GitHub Release are created independently of updating main, so a protected main never blocks a release. Without a `release_token`, the pull request is opened with `GITHUB_TOKEN`; pull request checks do not run for `GITHUB_TOKEN`-created pull requests, so protected repositories should provide a PAT or GitHub App token via the `release_token` secret (for example the organization secret `METANORMA_CI_PAT_TOKEN`).

**Usage:**
```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      next_version:
        description: 'Next version: 1.x.y, minor, patch, or skip'
        required: false
        default: 'patch'
        type: string
      create_release:
        description: 'Create a GitHub Release'
        required: false
        type: boolean
        default: true

permissions:
  contents: write
  pull-requests: write
  id-token: write

jobs:
  release:
    uses: actions-mn/shared/.github/workflows/release.yml@main
    with:
      next_version: ${{ inputs.next_version }}
      create_release: ${{ inputs.create_release }}
    secrets:
      release_token: ${{ secrets.METANORMA_CI_PAT_TOKEN }}
```

**Inputs:**

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `next_version` | Next version: `1.x.y`, `minor`, `patch`, or `skip`. `major` is rejected | No | `patch` |
| `create_release` | Whether to create a GitHub Release | No | `true` |
| `direct_push` | Attempt to push the release commit directly to main; requires a token whose actor bypasses branch protection. Falls back to a pull request on failure | No | `false` |
| `git_user_email` | Git user email for commits | No | `41898282+github-actions[bot]@users.noreply.github.com` |
| `git_user_name` | Git user name for commits | No | `github-actions[bot]` |
| `release_body` | Custom release body template | No | `''` |

**Secrets:**

| Secret | Description | Required |
|--------|-------------|----------|
| `release_token` | PAT or GitHub App token used for the release branch, tags and pull request. Defaults to `GITHUB_TOKEN` | No |

### update-major-version.yml

Reusable workflow for updating the `v1` major version tag. Can also be used as a rollback tool to point `v1` to a specific commit or tag. Only `v1` is accepted; any other major version tag (for example `v2` or `v3`) is rejected.

**What it does:**
1. Checks out the repository with full history
2. Validates that the major version tag is `v1` and the target exists
3. Configures git user
4. Force-updates the `v1` tag to point to the target
5. Pushes the updated tag

**Usage:**
```yaml
name: Update Main Version

on:
  workflow_dispatch:
    inputs:
      major_version:
        description: 'The major version tag to update (only v1 is supported)'
        required: true
        type: choice
        default: v1
        options:
          - v1
      target:
        description: 'The tag or reference to point to'
        required: true
        type: string

permissions:
  contents: write

jobs:
  update-tag:
    uses: actions-mn/shared/.github/workflows/update-major-version.yml@main
    with:
      major_version: ${{ inputs.major_version }}
      target: ${{ inputs.target }}
```

**Inputs:**

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `major_version` | The major version tag to update. Only `v1` is supported | Yes | - |
| `target` | The tag or reference to point to | Yes | - |

## Setting Up a New actions-mn Action

### 1. Package Structure

Your action should have the following structure:

```
my-action/
├── .github/
│   └── workflows/
│       ├── test.yml
│       ├── check-dist.yml
│       ├── release.yml
│       └── update-main-version.yml
├── src/
│   └── main.ts
├── dist/
│   └── index.cjs
├── action.yml
├── package.json
├── tsconfig.json
└── README.md
```

### 2. Required npm Scripts

Your `package.json` must have these scripts:

```json
{
  "scripts": {
    "build": "tsc --noEmit && esbuild src/main.ts --bundle --platform=node --target=node24 --format=cjs --outfile=dist/index.cjs --minify --sourcemap",
    "format": "prettier --write '**/*.ts'",
    "format-check": "prettier --check '**/*.ts'",
    "test": "vitest"
  }
}
```

NOTE: We use `.cjs` extension because `package.json` has `"type": "module"` which makes Node.js treat `.js` files as ESM. Since esbuild outputs CJS format (for compatibility with `@actions/cache` dependencies), we use `.cjs` to ensure proper module resolution.

Optional scripts:
```json
{
  "scripts": {
    "lint": "eslint src"
  }
}
```

### 3. Workflow Files

Create `.github/workflows/test.yml`:

```yaml
name: test

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  lint-test:
    uses: actions-mn/shared/.github/workflows/lint-test.yml@main

  # Add your integration tests here, depending on the lint-test job
  integration-test:
    needs: lint-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: ./
      - run: your-command --version
```

Create `.github/workflows/check-dist.yml`:

```yaml
name: Check dist

on:
  push:
    branches: [main]
    paths_ignore:
      - '**.md'
  pull_request:
    paths_ignore:
      - '**.md'
  workflow_dispatch:

jobs:
  check-dist:
    uses: actions-mn/shared/.github/workflows/check-dist.yml@main
```

Create `.github/workflows/release.yml`:

```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      next_version:
        description: 'Next version: 1.x.y, minor, patch, or skip'
        required: false
        default: 'patch'
        type: string
      create_release:
        description: 'Create a GitHub Release'
        required: false
        type: boolean
        default: true

permissions:
  contents: write
  pull-requests: write
  id-token: write

jobs:
  release:
    uses: actions-mn/shared/.github/workflows/release.yml@main
    with:
      next_version: ${{ inputs.next_version }}
      create_release: ${{ inputs.create_release }}
    secrets:
      release_token: ${{ secrets.METANORMA_CI_PAT_TOKEN }}
```

Create `.github/workflows/update-main-version.yml`:

```yaml
name: Update Main Version

on:
  workflow_dispatch:
    inputs:
      major_version:
        description: 'The major version tag to update (only v1 is supported)'
        required: true
        type: choice
        default: v1
        options:
          - v1
      target:
        description: 'The tag or reference to use'
        required: true

permissions:
  contents: write

jobs:
  tag:
    uses: actions-mn/shared/.github/workflows/update-major-version.yml@main
    with:
      major_version: ${{ inputs.major_version }}
      target: ${{ inputs.target }}
```

Create `.github/dependabot.yml`:

```yaml
version: 2

updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    groups:
      minor-npm-dependencies:
        update-types: [minor, patch]
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    groups:
      minor-actions-dependencies:
        update-types: [minor, patch]
```

### 4. TypeScript Configuration

Recommended `tsconfig.json` for actions-mn actions:

```json
{
  "compilerOptions": {
    "target": "ES2024",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": ["ES2024"],
    "outDir": "./lib",
    "rootDir": "./src",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "verbatimModuleSyntax": true
  },
  "include": ["src/**/*"],
  "exclude": ["__tests__", "lib", "node_modules", "dist", "vitest.config.ts"]
}
```

### 5. Recommended Dependencies

```json
{
  "dependencies": {
    "@actions/core": "^3.0.0",
    "@actions/exec": "^3.0.0",
    "@actions/io": "^3.0.2"
  },
  "devDependencies": {
    "@types/node": "^24.x",
    "esbuild": "^0.27.0",
    "prettier": "^3.8.0",
    "typescript": "^5.9.0",
    "vitest": "^4.0.0"
  }
}
```

## Best Practices

### Versioning

- actions-mn actions always stay on the `v1` major tag: `v1` points to the latest `1.x.y` release so consumers using `@v1` receive every update
- Use semantic versioning within the `1.x.y` line; do not create or move `v2`/`v3` major tags
- Every action reference in documentation and workflows uses `@v1`
- Add `.github/dependabot.yml` so GitHub Actions pins stay current

### README Badges

Include CI status badges in your README:

```markdown
[![Build and Test](https://github.com/actions-mn/YOUR-ACTION/actions/workflows/test.yml/badge.svg)](https://github.com/actions-mn/YOUR-ACTION/actions/workflows/test.yml)
```

### Committing dist/

For GitHub Actions, the `dist/index.cjs` file must be committed to the repository. Always run `npm run build` before committing changes to ensure `dist/` is up to date.

## Templates

### .gitignore

A canonical `.gitignore` template is provided at `templates/gitignore`. All actions-mn repositories should use this template to ensure consistency.

**To update your .gitignore:**
```bash
cp /path/to/shared/templates/gitignore /path/to/your-action/.gitignore
```

**What it covers:**
- Node.js (node_modules, lock files)
- Build outputs (lib/, *.tsbuildinfo) - NOTE: dist/ is NOT ignored since GitHub Actions require committed dist/
- IDE/Editors (.vscode, .idea, vim swap files)
- OS files (.DS_Store, Thumbs.db)
- Testing (coverage/, .nyc_output/)
- Temporary files (*.log, *.tmp, *.tgz)
- AI context files (CLAUDE.md, .claude/, .cursor/)

## Adding New Shared Workflows

When adding a new reusable workflow:

1. Create the workflow file in `.github/workflows/`
2. Use `on: workflow_call` to make it reusable
3. Document all inputs and secrets
4. Update this README with usage examples
5. Test the workflow from a consumer repository

## Related Repositories

- [actions-mn/setup](https://github.com/actions-mn/setup) - Set up Metanorma toolchain
- [actions-mn/site-gen](https://github.com/actions-mn/site-gen) - Generate Metanorma sites

## License

MIT
