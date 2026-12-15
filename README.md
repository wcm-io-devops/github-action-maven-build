<img src="https://wcm.io/images/favicon-16@2x.png"/> github-action-maven-build
======

Composite GitHub Action that verifies a Maven Build.

Usage example:

```yaml
# Build validation

name: Build

on:
  push:
    branches:
      - develop
  pull_request:
  workflow_dispatch:

jobs:
  build:

    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        java: [17, 21, 25]
        os: [ubuntu-latest]
        distribution: [temurin]

    steps:
      - name: Maven Build
        uses: wcm-io-devops/github-action-maven-build@v1
        with:
          java-version: ${{ matrix.java }}
          maven-executable: ./mvnw
```

For all parameters, see [action.yml](action.yml).

Maven dependencies are cached per OS, architecture, Java version, and hash of POMs, Maven extensions, and `.maven-settings.xml`. If that hash changes, an earlier cache for the same OS, architecture, and Java version can be restored. Maven Wrapper distributions are cached separately when wrapper properties are present. GitHub Actions cache scope restrictions apply.

The default Maven arguments include `--ignore-transitive-repositories`, which ignores remote repositories introduced by transitive dependencies. This requires Maven 3.9.7 or later. If you override `maven-verify-args`, include the option there to retain this behavior.

## Releasing

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags).
