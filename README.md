# Central GitHub Workflows

Central reusable GitHub Actions workflows and configurations.

## Ruff

The Ruff workflow performs:

- Ruff linting
- Import sorting checks
- Ruff formatting checks

### Usage

Create `.github/workflows/ruff.yml` in the consuming repository:

```yaml
---
name: Ruff

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  ruff:
    uses: AB-Gemeinde-Botzingen/github-workflows/.github/workflows/ruff.yaml@main
```

### Custom Python version

```yaml
jobs:
  ruff:
    uses: AB-Gemeinde-Botzingen/github-workflows/.github/workflows/ruff.yaml@main
    with:
      python-version: "3.14"
```

### Custom working directory

```yaml
jobs:
  ruff:
    uses: AB-Gemeinde-Botzingen/github-workflows/.github/workflows/ruff.yml@main
    with:
      working-directory: "./backend"
```
## Compile Python
### Usage
Create `.github/workflows/compile.yml` in the consuming repository:
```yaml
---
name: Ruff

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  ruff:
    uses: AB-Gemeinde-Botzingen/github-workflows/.github/workflows/python-compile.yaml@main
```
