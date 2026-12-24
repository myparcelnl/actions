# GitHub Actions

![GitHub tag (latest by date)](https://img.shields.io/github/v/tag/myparcelnl/actions?style=for-the-badge)

A collection of reusable GitHub Actions that MyParcel uses in its own workflows. Use an action in a step of your
workflow, for example `uses: myparcelnl/actions/semantic-release@v6`. Most actions are composite actions. Some run
JavaScript.

## Overview

- [General usage](#general-usage)
- [Actions](#actions)
  - [Authentication](#authentication)
    - [setup-app-credentials](#setup-app-credentials)
    - [setup-git-credentials](#setup-git-credentials)
  - [AWS](#aws)
    - [aws-setup](#aws-setup)
    - [aws-s3-sync](#aws-s3-sync)
  - [PHP](#php)
    - [composer-install](#composer-install)
    - [composer-update](#composer-update)
    - [composer-behat](#composer-behat)
    - [composer-pest](#composer-pest)
    - [composer-phpstan](#composer-phpstan)
    - [composer-create-env-file](#composer-create-env-file)
  - [Testing](#testing)
    - [codecov-coverage](#codecov-coverage)
    - [codecov-test-results](#codecov-test-results)
    - [collect-test-results](#collect-test-results)
  - [Docker](#docker)
    - [build-docker-image](#build-docker-image)
    - [pull-docker-image](#pull-docker-image)
  - [Releasing](#releasing)
    - [semantic-release](#semantic-release)
  - [Git](#git)
    - [has-refs-between](#has-refs-between)
    - [rebase](#rebase)
    - [update-tags](#update-tags)
    - [compare-branches](#compare-branches)
  - [GitHub](#github)
    - [find-artifact](#find-artifact)
    - [get-github-token](#get-github-token)
    - [pr-assign-author](#pr-assign-author)
    - [pr-dependabot-description](#pr-dependabot-description)
    - [pr-dismiss-review](#pr-dismiss-review)
    - [pr-jira-sync](#pr-jira-sync)
    - [pr-label-by-review](#pr-label-by-review)
    - [pr-post-artifacts](#pr-post-artifacts)
    - [pr-validate-title-conventional](#pr-validate-title-conventional)
    - [rebase-prs](#rebase-prs)
    - [repository-dispatch](#repository-dispatch)
    - [stale](#stale)
    - [toggle-label](#toggle-label)
    - [create-or-update-comment](#create-or-update-comment)
  - [Nx](#nx)
    - [nx-cache](#nx-cache)
    - [nx-run](#nx-run)
    - [nx-run-many](#nx-run-many)
  - [PDK](#pdk)
    - [pdk-setup](#pdk-setup)
    - [pdk-setup-backend](#pdk-setup-backend)
    - [pdk-setup-frontend](#pdk-setup-frontend)
    - [pdk-cache](#pdk-cache)
    - [pdk-builder](#pdk-builder)
    - [pdk-create-docker-command](#pdk-create-docker-command)
    - [pdk-release](#pdk-release)
    - [pdk-semantic-release](#pdk-semantic-release)
    - [pdk-prerelease](#pdk-prerelease)
    - [pdk-custom-build](#pdk-custom-build)
  - [Miscellaneous](#miscellaneous)
    - [bun-install](#bun-install)
    - [bundlewatch](#bundlewatch)
    - [create-cache-keys](#create-cache-keys)
    - [deprecated](#deprecated)
    - [format-string](#format-string)
    - [hash-string](#hash-string)
  - [Deprecated actions](#deprecated-actions)
- [App inputs](#app-inputs)
- [Contributing](#contributing)

## General usage

### Versioning

The actions use semantic versioning. A breaking change is only released in a major version.
Minor versions are features, additions and improvements, and patch versions are
bug fixes. **Use a major version.**

| Version | Constraint              |
| ------- | :---------------------- |
| v6      | `>= v6.0.0 && < v7.0.0` |
| v6.0    | `>= v6.0.0 && < v6.1.0` |
| v6.0.0  | `v6.0.0`                |

You can also use `main` to always use the latest actions, but this is not
recommended as this will also include breaking changes.

#### Major example

```yaml
- uses: myparcelnl/actions/semantic-release@v6
```

Will use every minor and patch update within `v6.x.x`.

#### Minor example

```yaml
- uses: myparcelnl/actions/semantic-release@v6.0
```

Will use every patch update within `v6.0.x`.

## Actions

### Authentication

#### setup-app-credentials

[Source](setup-app-credentials/action.yml)

Generate credentials for a [GitHub app].

##### Example

```yaml
- uses: myparcelnl/actions/setup-app-credentials@v6
  with:
    app-id: ${{ secrets.APP_ID }}
    private-key: ${{ secrets.APP_PRIVATE_KEY }}

- uses: namespace/any-other-action
  with:
    token: ${{ steps.setup-app-credentials.outputs.token }}
```

##### Inputs

| Required | Name                | Description                                              | Example                          | Default                                         |
| -------- | ------------------- | -------------------------------------------------------- | -------------------------------- | ----------------------------------------------- |
| Yes      | `app-id`            | The app ID of the app.                                   | `${{ secrets.APP_ID }}`          | –                                               |
| Yes      | `private-key`       | The private key of the app.                              | `${{ secrets.APP_PRIVATE_KEY }}` | –                                               |
| No       | `owner`             | The owner of the GitHub App installation.                | `myparcelnl`                     | The owner of the current repository             |
| No       | `repositories`      | The repositories to install the GitHub App on.           | `pdk,js-pdk`                     | The current repository, when `owner` is not set |
| No       | `skip-token-revoke` | When truthy, the token is not revoked when the job ends. | `true`                           | `false`                                         |
| No       | `github-api-url`    | The URL of the GitHub REST API.                          | `https://api.github.com`         | `${{ github.api_url }}`                         |

The action passes these inputs to [actions/create-github-app-token](https://github.com/actions/create-github-app-token).

##### Outputs

| Name        | Description                  | Example                                |
| ----------- | ---------------------------- | -------------------------------------- |
| `name`      | The name of the app.         | `my-app`                               |
| `token`     | The GitHub token of the app. | `***`                                  |
| `git-name`  | The name to use with git.    | `my-app[bot]`                          |
| `git-email` | The email to use with git.   | `my-app[bot]@users.noreply.github.com` |

See also [setup-git-credentials] for setting up git using a [GitHub app].

#### setup-git-credentials

[Source](setup-git-credentials/action.yml)

Generate credentials for a [GitHub app]. Uses [setup-app-credentials], then sets authentication data in git config and environment variables `GIT_USER`, `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME` and `GIT_COMMITTER_EMAIL`.

##### Example

```yaml
- uses: myparcelnl/actions/setup-git-credentials@v6
  id: credentials
  with:
    app-id: ${{ secrets.APP_ID }}
    private-key: ${{ secrets.APP_PRIVATE_KEY }}

- uses: namespace/any-other-action
  with:
    token: ${{ steps.credentials.outputs.token }}
```

##### Inputs

The same inputs as [setup-app-credentials](#setup-app-credentials).

##### Outputs

The same outputs as [setup-app-credentials](#setup-app-credentials).

### AWS

#### aws-setup

[Source](aws-setup/action.yml)

Setup AWS credentials for use with other AWS actions.

##### Example

```yaml
- uses: myparcelnl/actions/aws-setup@v6
  with:
    access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    region: eu-west-1
```

##### Inputs

| Required | Name                | Description                | Example                                | Default |
| -------- | ------------------- | -------------------------- | -------------------------------------- | ------- |
| Yes      | `access-key-id`     | The AWS access key ID.     | `${{ secrets.AWS_ACCESS_KEY_ID }}`     | –       |
| Yes      | `secret-access-key` | The AWS secret access key. | `${{ secrets.AWS_SECRET_ACCESS_KEY }}` | –       |
| Yes      | `region`            | The AWS region.            | `eu-west-1`                            | –       |

#### aws-s3-sync

[Source](aws-s3-sync/action.yml)

Sync a directory to an S3 bucket. Optionally invalidates a CloudFront distribution afterwards. Must be run after [aws-setup].

##### Example

```yaml
- uses: myparcelnl/actions/aws-setup@v6
  with:
    access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    region: eu-west-1

- uses: myparcelnl/actions/aws-s3-sync@v6
  with:
    source: dist
    bucket: my-bucket
    distribution-id: E1234567890ABC
```

##### Inputs

| Required | Name              | Description                                                                               | Example                     | Default |
| -------- | ----------------- | ----------------------------------------------------------------------------------------- | --------------------------- | ------- |
| Yes      | `source`          | The directory to sync.                                                                    | `dist`                      | –       |
| Yes      | `bucket`          | Name of the S3 bucket to sync to.                                                         | `${{ secrets.AWS_BUCKET }}` | –       |
| No       | `distribution-id` | The CloudFront distribution ID. When set, the distribution is invalidated after the sync. | `E1234567890ABC`            | –       |

### PHP

#### composer-install

[Source](composer-install/action.yml)

1. Pulls [`myparcelnl/php-xd`]

- You can change the php version by passing `php-version`.

2. Handles composer cache
3. Runs `composer install` with passed arguments

- You can add additional flags by passing the `composer-args` option.

##### Example

```yaml
- uses: myparcelnl/actions/composer-install@v6
  with:
    php-version: '8.0'
    composer-args: |
      --no-dev
      --no-plugins
```

##### Inputs

| Required | Name            | Description                                     | Example        | Default   |
| -------- | --------------- | ----------------------------------------------- | -------------- | --------- |
| No       | `command`       | The command to run                              | `update`       | `install` |
| No       | `composer-args` | Arguments to pass to Composer. Multiline string | `--no-scripts` | –         |
| No       | `flags`         | Deprecated. Use `composer-args`                 | `--no-scripts` | –         |
| No       | `php-version`   | The PHP version to use                          | `8.0`          | `7.2`     |

The action always passes `--no-interaction`, `--no-plugins`, `--no-progress`, `--no-scripts` and
`--optimize-autoloader` to Composer.

##### Outputs

| Name       | Description                                                                           | Example                         |
| ---------- | ------------------------------------------------------------------------------------- | ------------------------------- |
| `image`    | The image name that was used to install dependencies. Can be used in subsequent jobs. | `ghcr.io/myparcelnl/php-xd:7.4` |
| `env-file` | The filename of the env file that was created.                                        | `.env-123-1700000000.local.tmp` |

#### composer-update

[Source](composer-update/action.yml)

1. Runs [composer-install] with `command: update`.

##### Example

```yaml
- uses: myparcelnl/actions/composer-update@v6
  with:
    php-version: '8.0'
    composer-args: |
      --no-dev
      --no-plugins
```

##### Inputs

Same as [composer-install], but without `command`.

##### Outputs

Same as [composer-install].

#### composer-behat

[Source](composer-behat/action.yml)

Run [Behat](https://docs.behat.org/en/latest/) through composer.

1. Runs [composer-install] or uses the provided image.
2. Runs `vendor/bin/behat` in container.

##### Inputs

| Required | Name          | Description                                                | Example             | Default |
| -------- | ------------- | ---------------------------------------------------------- | ------------------- | ------- |
| No       | `image`       | PHP Docker image to use                                    | `php:8.1`           | –       |
| No       | `php-version` | PHP version to use. If image is set, this will be ignored. | `8.1`               | `7.4`   |
| No       | `php-args`    | Arguments to pass to PHP. Should be a multiline string.    | `-dmemory_limit=2G` | –       |
| No       | `behat-args`  | Arguments to pass to Behat. Should be a multiline string.  | `--tags=@api`       | –       |
| No       | `args`        | Deprecated. Use `behat-args`.                              | `--tags=@api`       | –       |

#### composer-pest

[Source](composer-pest/action.yml)

Run [Pest](https://pestphp.com/) through composer.

1. Runs [composer-install].
2. Runs `vendor/bin/pest` in container.

##### Inputs

| Required | Name          | Description                                                | Example            | Default |
| -------- | ------------- | ---------------------------------------------------------- | ------------------ | ------- |
| No       | `image`       | PHP Docker image to use                                    | `php:8.1`          | –       |
| No       | `php-version` | PHP version to use. If image is set, this will be ignored. | `8.1`              | `7.4`   |
| No       | `php-args`    | Arguments to pass to PHP. Should be a multiline string.    | `-dpcov.enabled=0` | –       |
| No       | `pest-args`   | Arguments to pass to Pest. Should be a multiline string.   | `--retry`          | –       |
| No       | `args`        | Deprecated. Use `pest-args`.                               | `--retry`          | –       |

#### composer-phpstan

[Source](composer-phpstan/action.yml)

Run [PHPStan](https://phpstan.org/) through composer.

1. Runs [composer-install] or uses the provided image.
2. Runs `vendor/bin/phpstan` in container.

##### Inputs

| Required | Name           | Description                                                 | Example                        | Default                        |
| -------- | -------------- | ----------------------------------------------------------- | ------------------------------ | ------------------------------ |
| No       | `command`      | The PHPStan command to run.                                 | `analyse`                      | `analyse`                      |
| No       | `config-file`  | PHPStan configuration file                                  | `phpstan.neon`                 | –                              |
| No       | `cache-dir`    | PHPStan cache directory                                     | `./tmp/phpstan`                | `/tmp/phpstan`                 |
| No       | `cache-hash`   | Hash to use for caching                                     | `${{ hashFiles('src/**/*') }}` | `${{ hashFiles('**/*.php') }}` |
| No       | `image`        | PHP Docker image to use                                     | `php:8.1`                      | –                              |
| No       | `php-version`  | PHP version to use. If image is set, this will be ignored.  | `8.1`                          | `7.4`                          |
| No       | `php-args`     | Arguments to pass to PHP. Should be a multiline string.     | `-dpcov.enabled=0`             | –                              |
| No       | `phpstan-args` | Arguments to pass to PHPStan. Should be a multiline string. | `--level=7`                    | –                              |

#### composer-create-env-file

[Source](composer-create-env-file/action.yml)

Create an env file with the `COMPOSER_*` environment variables, for use with `docker run --env-file`. The other
`composer-*` actions use it.

##### Outputs

| Name       | Description                           | Example                         |
| ---------- | ------------------------------------- | ------------------------------- |
| `filename` | The filename of the created env file. | `.env-123-1700000000.local.tmp` |

### Testing

#### codecov-coverage

[Source](codecov-coverage/action.yml)

Replacement for [codecov/codecov-action] that supports glob input in `files`.

1. Runs [tj-actions/glob](https://github.com/tj-actions/glob) with the provided `files` input.
2. Runs [codecov/codecov-action] with the resolved files.

##### Example

```yaml
- uses: myparcelnl/actions/codecov-coverage@v6
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    flags: unit,frontend
    files: |
      frontend/**/coverage/*.xml

- uses: myparcelnl/actions/codecov-coverage@v6
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    flags: unit,backend
    files: |
      backend/**/coverage/*.xml
```

##### Inputs

| Required | Name    | Description                                                                | Example          | Default |
| -------- | ------- | -------------------------------------------------------------------------- | ---------------- | ------- |
| No       | `files` | Glob pattern or list of files to find results files, separated by newlines | `coverage/*.xml` | –       |

The following inputs are copied from the [codecov/codecov-action] action:

- `token`
- `flags`
- `name`
- `plugins`
- `version`
- `working-directory`

#### codecov-test-results

[Source](codecov-test-results/action.yml)

Replacement for [codecov/codecov-action] with `report_type: test_results` that supports glob input in `files`.

1. Runs [tj-actions/glob](https://github.com/tj-actions/glob) with the provided `files` input.
2. Runs [codecov/codecov-action] with `report_type: test_results` and the resolved files.

##### Example

```yaml
- uses: myparcelnl/actions/codecov-test-results@v6
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    flags: unit,frontend
    files: |
      frontend/**/junit.xml

- uses: myparcelnl/actions/codecov-test-results@v6
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    flags: unit,backend
    files: |
      backend/**/junit.xml
```

##### Inputs

| Required | Name    | Description                                                                | Example        | Default |
| -------- | ------- | -------------------------------------------------------------------------- | -------------- | ------- |
| No       | `files` | Glob pattern or list of files to find results files, separated by newlines | `**/junit.xml` | –       |

The following inputs are copied from the [codecov/codecov-action] action:

- `token`
- `flags`
- `name`
- `version`
- `working-directory`

#### collect-test-results

[Source](collect-test-results/action.yml)

Collect the coverage files and JUnit files of the packages of a pnpm workspace in one directory each, so that you can
upload them with [codecov-coverage](#codecov-coverage) and [codecov-test-results](#codecov-test-results). Only pnpm
workspaces are supported.

##### Example

```yaml
- uses: myparcelnl/actions/collect-test-results@v6

- uses: myparcelnl/actions/codecov-coverage@v6
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    files: coverage/*.xml

- uses: myparcelnl/actions/codecov-test-results@v6
  with:
    token: ${{ secrets.CODECOV_TOKEN }}
    files: junit/*.xml
```

##### Inputs

| Required | Name            | Description                                   | Example             | Default               |
| -------- | --------------- | --------------------------------------------- | ------------------- | --------------------- |
| No       | `coverage-file` | The coverage file in each package.            | `coverage/lcov.xml` | `coverage/clover.xml` |
| No       | `junit-file`    | The JUnit file in each package.               | `reports/junit.xml` | `junit.xml`           |
| No       | `coverage-dir`  | The directory to store the coverage files in. | `all-coverage`      | `coverage`            |
| No       | `junit-dir`     | The directory to store the JUnit files in.    | `all-junit`         | `junit`               |

### Docker

#### build-docker-image

[Source](build-docker-image/action.yml)

Builds a docker image from a Dockerfile. Build results are cached between jobs using `mode=gha`.

##### Inputs

| Required | Name                | Description                        | Example                               | Default                    |
| -------- | ------------------- | ---------------------------------- | ------------------------------------- | -------------------------- |
| No       | `image`             | Image name                         | `my-name/my-image`                    | `${{ github.repository }}` |
| No       | `context`           | Directory to build from            | `./docker`                            | `.`                        |
| No       | `target`            | Target stage to build              | `prod`                                | –                          |
| No       | `registry`          | Packages registry to use           | `docker.io`                           | `ghcr.io`                  |
| No       | `registry-user`     | Username to log into registry with | `${{ secrets.DOCKER_REGISTRY_USER }}` | `${{ github.actor }}`      |
| Yes      | `registry-password` | Password to log into registry with | `${{ secrets.DOCKER_REGISTRY_PASS }}` | –                          |

##### Outputs

Also outputs `version`, `tags`, `labels`, `annotations`, `json` from [docker/metadata-action].

| Name           | Description                 | Example                 |
| -------------- | --------------------------- | ----------------------- |
| `tagged-image` | Created image name with tag | `my-name/my-image:main` |

##### Example

```yaml
- uses: myparcelnl/actions/build-docker-image@v6
  id: docker
  with:
    image: myparcelnl/php-sdk
    registry-user: ${{ github.actor }}
    registry-password: ${{ secrets.GITHUB_TOKEN }}

- run: docker run ${{ steps.docker.outputs.tagged-image }}
```

#### pull-docker-image

[Source](pull-docker-image/action.yml)

Pulls and caches a docker image. The cache key holds the digest of the tag in the registry, so a tag that was rebuilt
(for example the weekly `php-xd` build) is pulled again instead of loaded from the cache. Outputs the image name that
was input to provide an easy way to not have to repeat the image name in the rest of your workflow.

##### Inputs

| Required | Name              | Description                 | Example            | Default             |
| -------- | ----------------- | --------------------------- | ------------------ | ------------------- |
| Yes      | `image`           | Image name                  | `my-name/my-image` | –                   |
| No       | `cache-directory` | Directory to store cache in | `/path/to/cache`   | `/tmp/cache/docker` |

##### Outputs

| Name    | Description | Example            |
| ------- | ----------- | ------------------ |
| `image` | Image name  | `my-name/my-image` |

##### Example

```yaml
- uses: myparcelnl/actions/pull-docker-image@v6
  id: pull
  with:
    image: ghcr.io/myparcelnl/php-xd:7.4

- run: docker run ${{ steps.pull.outputs.image }}
```

### Releasing

#### semantic-release

[Source](semantic-release/action.yml)

Run [semantic-release]. Requires npm dependencies to be installed, with a `semantic-release` binary in
`node_modules/.bin` of the working directory or the repository root. With pnpm, add `semantic-release` as a direct
dependency. Outputs information on the release that was just made (or not). To publish to npm with npm trusted
publishing (OIDC), give the job `id-token: write` in its `permissions`. Pass other tokens through the environment.

##### Example

```yaml
- uses: myparcelnl/actions/semantic-release@v6
  id: release
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    dry-run: true

- name: 'Say "do something" if released'
  if: steps.release.outputs.released == 'true'
  #language=bash
  run: |
    echo "do something"
```

> Note: In dry-run mode, no summary will be printed, even if `write-summary` is set to `true`.

##### Inputs

| Required | Name                    | Description                                 | Example                       | Default |
| -------- | ----------------------- | ------------------------------------------- | ----------------------------- | ------- |
| Yes      | `token`                 | GitHub Personal access token                | `${{ secrets.GITHUB_TOKEN }}` | –       |
| No       | `write-summary`         | Write a summary to the GitHub action output | `false`                       | `true`  |
| No       | `dry-run`               | Run semantic release in dry-run mode        | `true`                        | `false` |
| No       | `semantic-release-args` | Additional semantic release arguments       | `--debug`                     | –       |
| No       | `working-directory`     | Directory to run semantic release in        | `./packages/my-package`       | –       |

##### Outputs

| Name                      | Description                                                             | Example  |
| ------------------------- | ----------------------------------------------------------------------- | -------- |
| `version`                 | The version that was just released, prefixed with "v"                   | `v1.2.3` |
| `previous-version`        | The version before the release, prefixed with "v"                       | `v1.2.2` |
| `version-number`          | The version number that was just released                               | `1.2.3`  |
| `previous-version-number` | The version number before the release                                   | `1.2.2`  |
| `release-type`            | The type of the new release. Can be "major", "minor", "patch" or "none" | `patch`  |
| `released`                | Whether a new version was released                                      | `true`   |

##### Example

```yaml
- uses: pnpm/setup@v3
  with:
    cache: true
    require-lockfile: true

- uses: myparcelnl/actions/semantic-release@v6
  id: release
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    write-summary: false
    semantic-release-args: --branches=my-branch

- run: echo ${{ steps.release.outputs.version }}
```

### Git

#### has-refs-between

[Source](has-refs-between/action.yml)

Check if there are refs between two refs. Compares the last tag to HEAD by default. Returns `true` if there are refs between the two, `false` otherwise.

This can be used to check if a new release needs to be done, for example.

##### Example

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0

- uses: myparcelnl/actions/has-refs-between@v6
  with:
    ref-a: 'v2.0.0'
    ref-b: 'main'
```

##### Inputs

| Required | Name    | Description    | Example  | Default                           |
| -------- | ------- | -------------- | -------- | --------------------------------- |
| false    | `ref-a` | The first ref  | `v2.0.0` | `last-tag` (resolved to last tag) |
| false    | `ref-b` | The second ref | `main`   | `HEAD`                            |

##### Outputs

| Name       | Description                                | Example           |
| ---------- | ------------------------------------------ | ----------------- |
| `has-refs` | Whether there are refs between ref A and B | `true` or `false` |

#### rebase

[Source](rebase/action.yml)

Rebase two branches and push.

##### Inputs

This action uses the [App inputs](#app-inputs), as well as the following:

| Required | Name                | Description                          | Example    | Default  |
| -------- | ------------------- | ------------------------------------ | ---------- | -------- |
| Yes      | `target`            | Target branch you wish to update.    | `develop`  | –        |
| Yes      | `base`              | Base branch to use to rebase target. | `main`     | –        |
| No       | `force`             | Force push.                          | `true`     | `false`  |
| No       | `remote`            | The remote to use                    | `upstream` | `origin` |
| No       | `continue-on-error` | Continue when rebasing fails         | `false`    | `true`   |

##### Example

```yaml
- uses: myparcelnl/actions/rebase@v6
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    base: main
    target: develop
    force: true
    remote: upstream
    continue-on-error: false
```

#### update-tags

[Source](update-tags/action.yml)

Update git tags to keep major and minor version in sync. Good for releasing
GitHub actions.

##### Inputs

| Required | Name    | Description                                       | Example | Default |
| -------- | ------- | ------------------------------------------------- | ------- | ------- |
| No       | `major` | Update the major version tag, for example `v2`.   | `false` | `true`  |
| No       | `minor` | Update the minor version tag, for example `v2.3`. | `true`  | `false` |

##### Example

```yaml
- uses: myparcelnl/actions/update-tags@v6
  with:
    minor: true
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

This takes the tag on the current commit, for example `v2.3.1` after
running [semantic-release], and parses it to determine which tags should be
updated.

If run with `minor: true`:

- Will add `v2` to the current commit
- Will add `v2.3` to the current commit

If run without `minor: true`, or with `minor: false`:

- Will add `v2` to the current commit.

#### compare-branches

[Source](compare-branches/action.yml)

Check if there are new commits in head that are not in base.

##### Inputs

| Required | Name     | Description                         | Example           | Default   |
| -------- | -------- | ----------------------------------- | ----------------- | --------- |
| No       | `base`   | The base branch to compare against  | `main`            | `main`    |
| No       | `head`   | The branch to check for new commits | `feat/my-feature` | `develop` |
| No       | `remote` | The remote to use                   | `upstream`        | `origin`  |

##### Outputs

| Name          | Description                                  | Example                                                           |
| ------------- | -------------------------------------------- | ----------------------------------------------------------------- |
| `diff`        | Whether the branches are different           | `true`                                                            |
| `commits`     | List of commits in head that are not in base | `• fix: fix a bug (3 days ago)`                                   |
| `compare-url` | Link to the compare view of both commits     | `https://github.com/myparcelnl/woocommerce/compare/main..develop` |

### GitHub

#### find-artifact

[Source](find-artifact/action.yml)

Find an artifact in a repository. Returns the ID of the artifact if it exists.

##### Example

```yaml
- uses: myparcelnl/actions/find-artifact@v6
  id: artifact
  with:
    artifact-name: my-artifact
    per-page: 10
    max-age: 12 # hours
```

##### Inputs

This action uses the [App inputs](#app-inputs), as well as the following:

| Required | Name            | Description                                | Example       | Default |
| -------- | --------------- | ------------------------------------------ | ------------- | ------- |
| Yes      | `artifact-name` | The name of the artifact to check for.     | `my-artifact` | –       |
| No       | `per-page`      | The number of artifacts to fetch per page. | `20`          | `20`    |
| No       | `max-age`       | The maximum age of the artifact in hours.  | `24`          | `24`    |

##### Outputs

| Name     | Description                                    | Example |
| -------- | ---------------------------------------------- | ------- |
| `id`     | The ID of the artifact, if it exists.          | `1234`  |
| `exists` | Whether the artifact exists in the repository. | `true`  |

#### get-github-token

[Source](get-github-token/action.yml)

Gets a GitHub token to use in the workflow. If `token` is passed, it will be used. Otherwise, an app token will be
generated. Either `token` or `app-id` and `private-key` must be passed.

Meant for use within other actions, because obviously you could just use the `token` input directly.

##### Example

```yaml
- uses: myparcelnl/actions/get-github-token@v6
  id: passed-token
  with:
    token: ${{ secrets.GITHUB_TOKEN }}

- uses: myparcelnl/actions/get-github-token@v6
  id: generated-token
  with:
    app-id: ${{ secrets.GITHUB_APP_ID }}
    private-key: ${{ secrets.GITHUB_APP_PRIVATE_KEY }}

- run: echo ${{ steps.passed-token.outputs.token }} # The GitHub token that was passed in.

- run: echo ${{ steps.generated-token.outputs.token }} # The GitHub token that was generated.
```

##### Inputs

This action uses the [App inputs](#app-inputs), as well as the following:

| Required | Name                | Description                                              | Example                  | Default                                         |
| -------- | ------------------- | -------------------------------------------------------- | ------------------------ | ----------------------------------------------- |
| No       | `owner`             | The owner of the GitHub App installation.                | `myparcelnl`             | The owner of the current repository             |
| No       | `repositories`      | The repositories to install the GitHub App on.           | `pdk,js-pdk`             | The current repository, when `owner` is not set |
| No       | `skip-token-revoke` | When truthy, the token is not revoked when the job ends. | `true`                   | `false`                                         |
| No       | `github-api-url`    | The URL of the GitHub REST API.                          | `https://api.github.com` | `${{ github.api_url }}`                         |

##### Outputs

| Name    | Description       | Example |
| ------- | ----------------- | ------- |
| `token` | The GitHub token. | `***`   |

#### pr-assign-author

[Source](pr-assign-author/action.yml)

Assign the author of a pull request to the pull request. For use with the `pull_request` event.

##### Example

```yaml
- uses: myparcelnl/actions/pr-assign-author@v6
  with:
    token: ${{ secrets.GITHUB_TOKEN }}

# Or, if you want to use a GitHub app:

- uses: myparcelnl/actions/pr-assign-author@v6
  with:
    app-id: ${{ secrets.GITHUB_APP_ID }}
    private-key: ${{ secrets.GITHUB_APP_PRIVATE_KEY }}
```

##### Inputs

See [App inputs](#app-inputs)

#### pr-dependabot-description

[Source](pr-dependabot-description/action.yml)

Replace the description of a Dependabot pull request with the body of Dependabot's commit message, and move the original description into a folded comment. For use with the `pull_request` event.

A repository that squashes with the pull request description as the commit message (`squash_merge_commit_message=PR_BODY`) otherwise copies the upstream release notes into the commit. A line like `BREAKING CHANGE:` in those notes then gives a false breaking change in the changelog.

The action only changes a pull request that Dependabot opened, and only on an event that Dependabot sent. An edit by a person does not start a rewrite.

When Dependabot rebases or recreates the pull request, after `@dependabot rebase`, `@dependabot recreate` or a change to the base branch, it writes its full description again just before it force-pushes. The release notes are then back until the action has run again. A merge in that window puts the release notes in the commit.

The action skips an edit while Dependabot's "rebasing" banner is in the description, and rewrites the description after Dependabot's next edit removes it.

With `commit-override: true`, the description starts with a `BEGIN_COMMIT_OVERRIDE` block for [release-please](https://github.com/googleapis/release-please#how-can-i-fix-release-notes). Edit the block to change what goes in the changelog, also after the merge.

- The action checks out the base and the head of the pull request, and reads the locked versions with `composer show --locked` and `pnpm list --lockfile-only`. It does not trust the versions in the Dependabot description, and it also sees packages that changed as a dependency of another package.
- For each version change of `myparcelnl/pdk` or a `@myparcel-dev/pdk-*` package, the block holds the lines from the upstream GitHub releases after the old version, up to and including the new version.
- The type of each line comes from the `changelog-sections` in the upstream `release-please-config.json` at that release. Without that file, `New Features` gives `feat`, `Bug Fixes` gives `fix`, `Performance Improvements` gives `perf` and `Reverts` gives `revert`.
- Without such a version change, the block holds the pull request title.
- The block never marks a breaking change, so a major PDK release does not give a major release of the plugin.

No code of the pull request runs, because the job has a write token: nothing installs, `--no-plugins --no-scripts` stops Composer plugins and scripts, `--ignore-pnpmfile` stops `.pnpmfile.cjs`, and the checkouts keep no credentials. pnpm comes from the `devEngines` or `packageManager` of the repository. Node 24 is for the Node step of this action.

##### Example

```yaml
on:
  pull_request:
    types: [opened, edited, synchronize]

jobs:
  dependabot-description:
    if: github.event.pull_request.user.login == 'dependabot[bot]'
    runs-on: ubuntu-24.04
    concurrency:
      group: dependabot-description-${{ github.event.pull_request.number }}
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: myparcelnl/actions/pr-dependabot-description@v6
```

Without `commit-override`, the job checks out no code of the pull request. With it, the action checks out the base and the head only for a pull request that Dependabot opened and an event that Dependabot sent, and runs no code from them (see above). The `concurrency` group makes one run wait for the other when Dependabot edits the description and pushes within seconds, so the notes comment is not posted twice.

##### Inputs

| Required | Name              | Description                                                                                    | Example                       | Default               |
| -------- | ----------------- | ---------------------------------------------------------------------------------------------- | ----------------------------- | --------------------- |
| No       | `token`           | GitHub token with `pull-requests: write` and `contents: read`.                                 | `${{ secrets.GITHUB_TOKEN }}` | `${{ github.token }}` |
| No       | `commit-override` | Put a `BEGIN_COMMIT_OVERRIDE` block with the upstream PDK and JS-PDK lines in the description. | `true`                        | `false`               |

##### Outputs

| Name        | Description                                                      | Example |
| ----------- | ---------------------------------------------------------------- | ------- |
| `rewritten` | `'true'` when the description was replaced, `'false'` otherwise. | `true`  |

#### pr-dismiss-review

[Source](pr-dismiss-review/action.yml)

Dismiss the "changes requested" review of a reviewer when a new review is requested from that reviewer. For use with the `pull_request` event, type `review_requested`.

GitHub keeps a pull request on "Changes requested" until the reviewer submits a new review. A push or a new review request does not change that. With this action, the pull request goes back to "Review required" when the author requests the review again.

- The action only dismisses the review of the reviewer who gets the new request. A request for changes from another reviewer stays.
- The action does nothing when the last review of that reviewer is an approval, or when the request is for a team.
- After the dismissal, the earlier request for changes no longer blocks the merge. The required approvals of the branch still apply.

##### Example

```yaml
on:
  pull_request:
    types: [review_requested]

jobs:
  dismiss-review:
    # A pull request from a fork gets a read-only token.
    if: github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-24.04
    permissions:
      pull-requests: write
    steps:
      - uses: myparcelnl/actions/pr-dismiss-review@v6
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
```

When the branch protection restricts who can dismiss a review, `GITHUB_TOKEN` is refused. Pass `app-id` and `private-key` of an app that is on that list instead.

##### Inputs

This action uses the [App inputs](#app-inputs), as well as the following:

| Required | Name      | Description                              | Example                   | Default                                                                             |
| -------- | --------- | ---------------------------------------- | ------------------------- | ----------------------------------------------------------------------------------- |
| No       | `message` | Message to show on the dismissed review. | `Review requested again.` | `A new review was requested, so the earlier request for changes no longer applies.` |

##### Outputs

| Name        | Description                                                | Example |
| ----------- | ---------------------------------------------------------- | ------- |
| `dismissed` | `'true'` when a review was dismissed, `'false'` otherwise. | `true`  |

#### pr-jira-sync

[Source](pr-jira-sync/action.yml)

Send the review status of a pull request to a Jira automation, so that its ticket follows the review. For use with the `pull_request_review` event, type `submitted`, and the `pull_request` event, type `review_requested`.

- When a reviewer requests changes, the action sends the status `Feedback`.
- When a review is requested, the action sends the status `Under review`.
- The action does nothing for a review that does not request changes, or when the pull request names no ticket.
- The action does nothing for a review of a bot or a review request for a bot, or for a review of a user who cannot write to the repository. Anyone can review a pull request in a public repository.

The action reads the tickets from the `Fixes INT-1234` lines of the description. Without such a line, it takes the key from the branch name, as in `feat/INT-1234-short-name`. A pull request with only a `Refs` line therefore still moves the ticket of its branch: the review is about the work of that ticket, also when the pull request does not complete it. A key in lower case is read as well.

The action does not move the ticket. It sends `{"issues": ["INT-1234"], "status": "Feedback"}` to the incoming webhook of a Jira automation. The automation makes the transition, and decides from which status a ticket may move.

The Jira automation is "PR review status vanuit GitHub". Its webhook URL and token are in 1Password, in the item "Jira automation: PR review status vanuit GitHub" in the vault "Team Integration", together with the owner and the admins of the automation. They are also in the organization secrets `JIRA_REVIEW_WEBHOOK_URL` and `JIRA_REVIEW_WEBHOOK_TOKEN`. Do not add them as repository secrets: a repository secret takes precedence over an organization secret with the same name, so a new token would then have to be replaced in each repository.

##### Example

```yaml
on:
  pull_request_review:
    types: [submitted]

  pull_request:
    types: [review_requested]

# One run at a time for each pull request. With `queue: max`, a new run does not cancel a run
# that waits, such as the sync of a request for changes. GitHub does not guarantee their order.
concurrency:
  group: '${{ github.workflow }}-${{ github.event.pull_request.number }}'
  queue: max

jobs:
  sync:
    # A pull request from a fork gets no secrets, so it cannot reach Jira.
    if: github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-24.04
    # GITHUB_TOKEN only reads the permission of the reviewer, which needs no extra permissions.
    permissions: {}
    steps:
      - uses: myparcelnl/actions/pr-jira-sync@v6
        with:
          webhook-url: ${{ secrets.JIRA_REVIEW_WEBHOOK_URL }}
          webhook-token: ${{ secrets.JIRA_REVIEW_WEBHOOK_TOKEN }}
```

##### Inputs

| Required | Name                       | Description                                               | Example                                    | Default               |
| -------- | -------------------------- | --------------------------------------------------------- | ------------------------------------------ | --------------------- |
| Yes      | `webhook-url`              | URL of the incoming webhook of the Jira automation.       | `${{ secrets.JIRA_REVIEW_WEBHOOK_URL }}`   | –                     |
| Yes      | `webhook-token`            | Secret of the incoming webhook of the Jira automation.    | `${{ secrets.JIRA_REVIEW_WEBHOOK_TOKEN }}` | –                     |
| No       | `token`                    | GitHub token to read the permission of the reviewer with. | `${{ secrets.GITHUB_TOKEN }}`              | `${{ github.token }}` |
| No       | `project-key`              | Key of the Jira project that holds the tickets.           | `INT`                                      | `INT`                 |
| No       | `status-changes-requested` | Status to send when a reviewer requests changes.          | `Feedback`                                 | `Feedback`            |
| No       | `status-review-requested`  | Status to send when a review is requested.                | `Under review`                             | `Under review`        |

##### Outputs

| Name     | Description                                                                               | Example    |
| -------- | ----------------------------------------------------------------------------------------- | ---------- |
| `status` | The status that was sent to Jira. Empty when nothing was sent.                            | `Feedback` |
| `issues` | The ticket keys that were sent to Jira, separated by spaces. Empty when nothing was sent. | `INT-1234` |

#### pr-label-by-review

[Source](pr-label-by-review/action.yml)

Label a pull request based on the review state. For use with the `pull_request_review` event.

1. Gets the amount of reviews needed.

- Uses `inputs.required-approvals` if passed.
- If this input is not passed, the action gets the number from the branch protection or the rulesets of the base
  branch, as `inputs.protection-type` says. For `branch-protection`, you need an app or access token with the
  `Administration` read permission.

2. Calculates whether the PR is approved or changes are requested.
3. Labels the PR accordingly, removing labels that are no longer relevant.

- If the PR is approved: `inputs.label-approved` is added, `inputs.label-changes-requested` is removed if it exists.
- If changes are requested: `inputs.label-changes-requested` is added, `inputs.label-approved` is removed if it
  exists.
- If the PR is not approved and no changes are requested: `inputs.label-approved`
  and `inputs.label-changes-requested` are removed if they exist.

##### Example

```yaml
- uses: myparcelnl/actions/pr-label-by-review@v6
  with:
    # Either a GitHub token or a GitHub app is required.
    token: ${{ secrets.GITHUB_TOKEN }}

    # Omit `token` and pass the following if you want to use a GitHub app:
    app-id: ${{ secrets.GITHUB_APP_ID }}
    private-key: ${{ secrets.GITHUB_APP_PRIVATE_KEY }}

    label-approved: 'yay' # The label to add when the PR is approved.
    label-changes-requested: 'nay' # The label to add when changes are requested.
    required-approvals: 2 # The number of reviews required to merge the PR. Should be passed only if you don't have an access token or app with the `Administration` read permission.
    protection-type: 'rulesets' # Whether to use branch protection or rulesets to determine the number of required reviews.
```

##### Inputs

This action uses the [App inputs](#app-inputs), as well as the following:

| Required | Name                      | Description                                                                                                                                       | Example          | Default             |
| -------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ------------------- |
| false    | `required-approvals`      | The number of reviews required to merge the PR. Can be passed if you don't have an access token or app with the `Administration` read permission. | `2`              | –                   |
| false    | `label-approved`          | The label to add when the PR is approved.                                                                                                         | `ready to merge` | `approved`          |
| false    | `label-changes-requested` | The label to add when changes are requested.                                                                                                      | `needs work`     | `changes requested` |
| false    | `protection-type`         | Whether to use `branch-protection` or `rulesets` to determine the number of required reviews.                                                     | `rulesets`       | `branch-protection` |
| false    | `ignore-bots`             | Ignore reviews from bot accounts, such as Copilot, when counting approvals.                                                                       | `false`          | `true`              |
| false    | `ignore-reviewers`        | Comma-separated list of reviewer logins to ignore when counting approvals.                                                                        | `octocat,hubot`  | –                   |

#### pr-post-artifacts

[Source](pr-post-artifacts/action.yml)

Post an artifact to a pull request. For use with the `workflow_run` event with `completed` type. Shows either success with link to artifact or failure depending on the outcome of the workflow.

Requires the referenced workflow to have produced an artifact using the `actions/upload-artifact` action.

##### Example

```yaml
name: 'Post PR Artifacts'

on:
  workflow_run:
    types:
      - completed

    workflows:
      - 'My PR Workflow' # The name of the workflow that produces the artifact

jobs:
  comment-success:
    runs-on: ubuntu-22.04
    steps:
      - uses: myparcelnl/actions/pr-post-artifacts@v6
        with:
          app-id: ${{ secrets.GITHUB_APP_ID }}
          private-key: ${{ secrets.GITHUB_APP_PRIVATE_KEY }}
```

##### Inputs

| Required | Name          | Description                 | Example                          | Default |
| -------- | ------------- | --------------------------- | -------------------------------- | ------- |
| false    | `app-id`      | The app ID of the app.      | `${{ secrets.APP_ID }}`          | –       |
| false    | `private-key` | The private key of the app. | `${{ secrets.APP_PRIVATE_KEY }}` | –       |

#### pr-validate-title-conventional

[Source](pr-validate-title-conventional/action.yml)

Validate the title of a pull request based on the conventional commit format. For use with the `pull_request` event.

##### Example

```yaml
- uses: myparcelnl/actions/pr-validate-title-conventional@v6
  with:
    token: ${{ secrets.GITHUB_TOKEN }}

# Or, if you want to use a GitHub app:

- uses: myparcelnl/actions/pr-validate-title-conventional@v6
  with:
    app-id: ${{ secrets.GITHUB_APP_ID }}
    private-key: ${{ secrets.GITHUB_APP_PRIVATE_KEY }}
```

##### Inputs

This action uses the [App inputs](#app-inputs).

##### Outputs

| Name      | Description                              | Example                         |
| --------- | ---------------------------------------- | ------------------------------- |
| `success` | Whether the PR title is valid.           | `true`                          |
| `error`   | Error in case the PR title is not valid. | `(string containing the error)` |

#### rebase-prs

[Source](rebase-prs/action.yml)

Wraps [`peter-evans/rebase`](https://github.com/peter-evans/rebase) with the ability to use a GitHub app easily.

- Uses [get-github-token] to get a token.
- Passes the token and other inputs to `peter-evans/rebase`.
- Sets `${{ github.repository_owner }}:*` as a default value for the `head` input to ignore forks.

##### Inputs

This action uses the [App inputs](#app-inputs), as well as the inputs from the original action.

#### repository-dispatch

[Source](repository-dispatch/action.yml)

Wraps [`peter-evans/repository-dispatch`](https://github.com/peter-evans/repository-dispatch) with the ability to use a GitHub app easily.

Usage is the same as the original action, but with the addition of the `app-id` and `private-key` inputs.

- Uses [get-github-token] to get a token.
- Passes the token and other inputs to `peter-evans/repository-dispatch`.

##### Inputs

This action uses the [App inputs](#app-inputs), as well as the inputs from the original action.

#### stale

[Source](stale/action.yml)

Mark issues and pull requests as stale after a period of inactivity. For use with the `schedule` event.

##### Example

```yaml
- uses: myparcelnl/actions/stale@v6
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    days-before-stale: 30
    days-before-pr-stale: 30
```

##### Inputs

This action uses the [App inputs](#app-inputs), as well as the following:

| Required | Name                      | Description                                              | Example | Default      |
| -------- | ------------------------- | -------------------------------------------------------- | ------- | ------------ |
| false    | `days-before-stale`       | Amount of days before an issue is marked as stale.       | `14`    | `60`         |
| false    | `days-before-issue-stale` | Amount of days before an issue is marked as stale.       | `14`    | – (inherit)  |
| false    | `days-before-pr-stale`    | Amount of days before a pull request is marked as stale. | `30`    | – (inherit)  |
| false    | `days-before-issue-close` | Amount of days before an issue is closed.                | `7`     | `14`         |
| false    | `days-before-pr-close`    | Amount of days before a pull request is closed.          | `14`    | `-1` (never) |

##### Outputs

| Name                | Description                                  | Example        |
| ------------------- | -------------------------------------------- | -------------- |
| `staled-issues-prs` | List of all staled issues and pull requests. | `[#1, #2, #3]` |
| `closed-issues-prs` | List of all closed issues and pull requests. | `[#1, #2, #3]` |

#### toggle-label

[Source](toggle-label/action.yml)

Toggle a label on a pull request on or off based on a boolean input, or automatically if `toggle` is omitted. For use
with the `pull_request` event.

##### Example

```yaml
- uses: myparcelnl/actions/toggle-label@v6
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    label: 'failing tests'
    toggle: ${{ steps.tests.outputs.failed }}
```

##### Inputs

This action uses the [App inputs](#app-inputs), as well as the following:

| Required | Name     | Description                            | Example         | Default |
| -------- | -------- | -------------------------------------- | --------------- | ------- |
| true     | `label`  | The label to toggle.                   | `failing tests` | –       |
| false    | `toggle` | Whether to toggle the label on or off. | `true`          | `auto`  |

#### create-or-update-comment

[Source](create-or-update-comment/action.yml)

Create or update a comment on an issue or pull request.

##### Example

```yaml
- uses: myparcelnl/actions/create-or-update-comment@v6
  with:
    app-id: ${{ secrets.GITHUB_APP_ID }}
    private-key: ${{ secrets.GITHUB_APP_PRIVATE_KEY }}
    identifier: 'my-unique-id'
    body: |-
      This is a comment.
      It can be multiline.
    issue-number: 123
    # When omitted, comment-id will be searched for based on the identifier.
    comment-id: 123456789
```

##### Inputs

This action uses the [App inputs](#app-inputs) (without `token`), as well as the following:

| Required | Name           | Description                              | Example         | Default |
| -------- | -------------- | ---------------------------------------- | --------------- | ------- |
| true     | `body`         | The body of the comment.                 | `failing tests` | –       |
| false    | `identifier`   | Hidden identifier to update the comment. | `my-unique-id`  | –       |
| false    | `issue-number` | The issue number to comment on.          | `123`           | –       |
| false    | `comment-id`   | The comment ID to update.                | `123456789`     | –       |

##### Outputs

| Name         | Description                                       | Example     |
| ------------ | ------------------------------------------------- | ----------- |
| `comment-id` | The ID of the comment that was created or updated | `572389429` |

### Nx

#### nx-cache

[Source](nx-cache/action.yml)

Save and restore the [Nx](https://nx.dev/) cache.

1. Runs [actions/cache] and caches `./.nx/cache` (default)

##### Inputs

| Required | Name             | Description                        | Example              | Default     |
| -------- | ---------------- | ---------------------------------- | -------------------- | ----------- |
| No       | `cache-dir`      | The nx cache directory             | `./path/to/nx/cache` | `.nx/cache` |
| No       | `max-cache-size` | Maximum size of the nx cache in KB | `4096`               | `8192`      |

##### Outputs

| Name        | Description                                           | Example |
| ----------- | ----------------------------------------------------- | ------- |
| `cache-hit` | Whether an exact match was found for the primary key. | `true`  |

#### nx-run

[Source](nx-run/action.yml)

Run `nx run` with the provided arguments.

1. Runs [nx-cache]
2. Runs `<prefix> nx run <target> <args>`.

##### Example

```yaml
- uses: myparcelnl/actions/nx-run@v6
  with:
    target: 'my-project:build'
    prefix: 'pnpm'
    cloud: true
    runner: 'cloud'
    args: '--exclude=some-project'
```

##### Inputs

| Required | Name             | Description                          | Example              | Default     |
| -------- | ---------------- | ------------------------------------ | -------------------- | ----------- |
| Yes      | `target`         | The target to run.                   | `my-project:build`   | -           |
| No       | `prefix`         | The prefix to use with `nx`.         | `pnpm`               | `pnpm exec` |
| No       | `args`           | Arguments to pass to the command.    | `--runner=cloud`     | -           |
| No       | `cache-dir`      | The nx cache directory               | `./path/to/nx/cache` | `.nx/cache` |
| No       | `max-cache-size` | Maximum size of the nx cache in KB   | `4096`               | `8192`      |
| No       | `cloud`          | Whether this will run using nx cloud | `true`               | `false`     |
| No       | `command`        | The command to run                   | `run-many`           | `run`       |
| No       | `runner`         | The runner to use                    | `cloud`              | -           |

#### nx-run-many

[Source](nx-run-many/action.yml)

Run `nx run-many` with the provided arguments.

1. Runs [nx-cache]
2. Runs `<prefix> nx run-many <args> --target=<target>`.

##### Example

```yaml
- uses: myparcelnl/actions/nx-run-many@v6
  with:
    target: 'build'
    prefix: 'pnpm'
    cloud: true
    runner: 'cloud'
    args: '--exclude=some-project'
```

##### Inputs

| Required | Name             | Description                           | Example                | Default     |
| -------- | ---------------- | ------------------------------------- | ---------------------- | ----------- |
| Yes      | `target`         | The target to run.                    | `build`                | -           |
| No       | `prefix`         | The prefix to use with `nx`.          | `pnpm`                 | `pnpm exec` |
| No       | `args`           | Arguments to pass to the command.     | `--all --runner=cloud` | -           |
| No       | `cache-dir`      | The nx cache directory                | `./path/to/nx/cache`   | `.nx/cache` |
| No       | `max-cache-size` | Maximum size of the nx cache in KB    | `4096`                 | `8192`      |
| No       | `cloud`          | Whether this will run using nx cloud  | `true`                 | `false`     |
| No       | `runner`         | The runner to use                     | `cloud`                | -           |
| No       | `parallel`       | How many commands can run in parallel | `1`                    | -           |

### PDK

These actions build and release a plugin that uses the MyParcel PDK (plugin development kit).

#### pdk-setup

[Source](pdk-setup/action.yml)

Runs [pdk-setup-backend](#pdk-setup-backend) and [pdk-setup-frontend](#pdk-setup-frontend).

##### Inputs

| Required | Name               | Description                                       | Example  | Default   |
| -------- | ------------------ | ------------------------------------------------- | -------- | --------- |
| No       | `php-version`      | PHP version to use.                               | `8.1`    | `7.4`     |
| No       | `composer-command` | The Composer command to run.                      | `update` | `install` |
| No       | `composer-dev`     | Whether to install the Composer dev dependencies. | `false`  | `true`    |

##### Outputs

| Name       | Description                                                       | Example                         |
| ---------- | ----------------------------------------------------------------- | ------------------------------- |
| `image`    | The image name that was used to set up the Composer dependencies. | `ghcr.io/myparcelnl/php-xd:7.4` |
| `env-file` | The filename of the env file that was created.                    | `.env-123-1700000000.local.tmp` |

#### pdk-setup-backend

[Source](pdk-setup-backend/action.yml)

Installs the Composer dependencies with [composer-install](#composer-install), without Composer plugins and scripts.

##### Inputs

The same inputs as [pdk-setup](#pdk-setup).

##### Outputs

The same outputs as [pdk-setup](#pdk-setup).

#### pdk-setup-frontend

[Source](pdk-setup-frontend/action.yml)

Sets up pnpm, installs the dependencies from `pnpm-lock.yaml` (required), restores the [Nx](https://nx.dev/) cache when
Nx is installed, and runs `pdk-builder translations`.

#### pdk-cache

[Source](pdk-cache/action.yml)

Caches the PHP data that the PDK app builder generates: PHP Scoper, the scoped source files and the scoped vendor files.

##### Inputs

| Required | Name                 | Description                                                                | Example          | Default                                                                |
| -------- | -------------------- | -------------------------------------------------------------------------- | ---------------- | ---------------------------------------------------------------------- |
| Yes      | `source-files`       | Glob patterns of the files that the source cache key is made from.         | `src/**/*.php`   | –                                                                      |
| No       | `vendor-files`       | Glob patterns of the files that the vendor cache key is made from.         | `composer.json`  | `composer.json`, `composer.lock`, `scoper.inc.php`, `scoper.*.inc.php` |
| No       | `vendor-key`         | Extra string for the vendor cache key, for example the Composer arguments. | `install-no-dev` | –                                                                      |
| No       | `php-version`        | PHP version that is used.                                                  | `8.1`            | `7.4`                                                                  |
| No       | `php-scoper-version` | PHP Scoper version.                                                        | `^0.18.0`        | `^0.18.0`                                                              |

#### pdk-builder

[Source](pdk-builder/action.yml)

Runs a command of `pdk-builder` (`@myparcel-dev/pdk-app-builder`) with `pnpm exec`. The package must be installed in
the project. When you pass `image`, the action passes a Docker command for that image to the builder.

##### Example

```yaml
- uses: myparcelnl/actions/pdk-builder@v6
  with:
    command: translations
```

##### Inputs

| Required | Name       | Description                                                                      | Example                         | Default |
| -------- | ---------- | -------------------------------------------------------------------------------- | ------------------------------- | ------- |
| Yes      | `command`  | The command to run.                                                              | `translations`                  | –       |
| No       | `image`    | PHP Docker image to use.                                                         | `ghcr.io/myparcelnl/php-xd:7.4` | –       |
| No       | `args`     | Additional arguments for the command. Should be a multiline string.              | `--version=1.0.0`               | –       |
| No       | `env-file` | The filename of the env file to use. Created when not passed and `image` is set. | `.env`                          | –       |

#### pdk-create-docker-command

[Source](pdk-create-docker-command/action.yml)

Creates the `docker run` command that [pdk-builder](#pdk-builder) uses. The output is empty when `image` is not set.

##### Inputs

| Required | Name       | Description              | Example                         | Default |
| -------- | ---------- | ------------------------ | ------------------------------- | ------- |
| Yes      | `env-file` | The env file to use.     | `.env-123.local.tmp`            | –       |
| No       | `image`    | PHP Docker image to use. | `ghcr.io/myparcelnl/php-xd:7.4` | –       |

##### Outputs

| Name             | Description                                       | Example |
| ---------------- | ------------------------------------------------- | ------- |
| `docker-command` | The docker command to use with the `pdk-builder`. | –       |

#### pdk-release

[Source](pdk-release/action.yml)

Runs [pdk-builder](#pdk-builder) and uploads the `dist/` directory as the artifact `release-<version>`. The package
must have been built.

##### Inputs

| Required | Name      | Description              | Example                         | Default   |
| -------- | --------- | ------------------------ | ------------------------------- | --------- |
| Yes      | `version` | Version to release.      | `1.2.3`                         | –         |
| Yes      | `image`   | PHP Docker image to use. | `ghcr.io/myparcelnl/php-xd:7.4` | –         |
| No       | `command` | The command to run.      | `prerelease`                    | `release` |

#### pdk-semantic-release

[Source](pdk-semantic-release/action.yml)

Runs [semantic-release](#semantic-release) for a plugin that uses the PDK. The release config must have the app builder
release step. The action authenticates as a GitHub app and sets up the backend, the frontend and the cache first.

##### Example

```yaml
- uses: myparcelnl/actions/pdk-semantic-release@v6
  with:
    app-id: ${{ secrets.APP_ID }}
    private-key: ${{ secrets.APP_PRIVATE_KEY }}
    source-files: |
      src/**/*
      config/**/*
      scoper.inc.php
```

##### Inputs

| Required | Name                 | Description                                                        | Example                          | Default                                                                |
| -------- | -------------------- | ------------------------------------------------------------------ | -------------------------------- | ---------------------------------------------------------------------- |
| Yes      | `app-id`             | The app ID of the app.                                             | `${{ secrets.APP_ID }}`          | –                                                                      |
| Yes      | `private-key`        | The private key of the app.                                        | `${{ secrets.APP_PRIVATE_KEY }}` | –                                                                      |
| Yes      | `source-files`       | Glob patterns of the files that the source cache key is made from. | `src/**/*.php`                   | –                                                                      |
| No       | `vendor-files`       | Glob patterns of the files that the vendor cache key is made from. | `composer.json`                  | `composer.json`, `composer.lock`, `scoper.inc.php`, `scoper.*.inc.php` |
| No       | `php-version`        | PHP version that is used.                                          | `8.1`                            | `7.4`                                                                  |
| No       | `php-scoper-version` | PHP Scoper version.                                                | `^0.18.0`                        | `^0.18.0`                                                              |

##### Outputs

| Name       | Description                    | Example |
| ---------- | ------------------------------ | ------- |
| `released` | Whether a release was made.    | `true`  |
| `version`  | The version that was released. | –       |

#### pdk-prerelease

[Source](pdk-prerelease/action.yml)

Creates prerelease artifacts for a plugin that uses the PDK. Works with the `pull_request`, `push`, `workflow_dispatch`
and `repository_dispatch` events. The `mode` input defaults to the name of the event.

##### Example

```yaml
- uses: myparcelnl/actions/pdk-prerelease@v6
  with:
    app-id: ${{ secrets.APP_ID }}
    private-key: ${{ secrets.APP_PRIVATE_KEY }}
    pr-number: ${{ github.event.pull_request.number }}
    source-files: |
      src/**/*
      config/**/*
      scoper.inc.php
```

##### Inputs

| Required | Name                 | Description                                                                                                                                                                              | Example                          | Default                                                                            |
| -------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- | ---------------------------------------------------------------------------------- |
| Yes      | `app-id`             | Not used: the action does not read it.                                                                                                                                                   | `${{ secrets.APP_ID }}`          | –                                                                                  |
| Yes      | `private-key`        | Not used: the action does not read it.                                                                                                                                                   | `${{ secrets.APP_PRIVATE_KEY }}` | –                                                                                  |
| Yes      | `source-files`       | Glob patterns of the files that the source cache key is made from.                                                                                                                       | `src/**/*.php`                   | –                                                                                  |
| No       | `ref`                | The ref to check out.                                                                                                                                                                    | `main`                           | `${{ github.event.client_payload.ref \|\| github.ref }}`                           |
| No       | `pr-number`          | Pull request number. Needed when `mode` is `pull_request`. On a `pull_request` event, pass `${{ github.event.pull_request.number }}`: the default is only set for `repository_dispatch`. | `123`                            | `${{ github.event.client_payload.pull_request.number }}`                           |
| No       | `mode`               | The mode to run in: `pull_request`, `push`, `workflow_dispatch` or `repository_dispatch`.                                                                                                | `push`                           | `${{ github.event_name }}`                                                         |
| No       | `vendor-files`       | Glob patterns of the files that the vendor cache key is made from.                                                                                                                       | `**/composer.json`               | `**/composer.json`, `**/composer.lock`, `**/scoper.inc.php`, `**/scoper.*.inc.php` |
| No       | `php-version`        | PHP version that is used.                                                                                                                                                                | `8.1`                            | `7.4`                                                                              |
| No       | `php-scoper-version` | PHP Scoper version.                                                                                                                                                                      | `^0.18.0`                        | `^0.18.0`                                                                          |

##### Outputs

| Name      | Description                    | Example |
| --------- | ------------------------------ | ------- |
| `version` | The version that was released. | –       |

#### pdk-custom-build

[Source](pdk-custom-build/action.yml)

Creates a build of a plugin with a specific ref of [`myparcelnl/pdk`](https://github.com/myparcelnl/pdk) and of
[`myparcelnl/js-pdk`](https://github.com/myparcelnl/js-pdk), and uploads it as a release artifact. With a ref
of `main`, the project keeps its own version of the JS PDK, and Composer installs the newest version of the PHP PDK that
`composer.json` allows. The action writes a summary of the build.

##### Example

```yaml
- uses: actions/checkout@v7

- uses: myparcelnl/actions/pdk-custom-build@v6
  with:
    php-pdk-ref: feat/my-feature
    source-files: |
      src/**/*
      config/**/*
      scoper.inc.php
```

##### Inputs

| Required | Name                 | Description                                                        | Example           | Default                                                                |
| -------- | -------------------- | ------------------------------------------------------------------ | ----------------- | ---------------------------------------------------------------------- |
| Yes      | `source-files`       | Glob patterns of the files that the source cache key is made from. | `src/**/*.php`    | –                                                                      |
| No       | `php-pdk-ref`        | Ref of `myparcelnl/pdk` to use.                                    | `feat/my-feature` | `main`                                                                 |
| No       | `js-pdk-ref`         | Ref of `myparcelnl/js-pdk` to use.                                 | `feat/my-feature` | `main`                                                                 |
| No       | `vendor-files`       | Glob patterns of the files that the vendor cache key is made from. | `composer.json`   | `composer.json`, `composer.lock`, `scoper.inc.php`, `scoper.*.inc.php` |
| No       | `php-version`        | PHP version that is used.                                          | `8.1`             | `7.4`                                                                  |
| No       | `php-scoper-version` | PHP Scoper version.                                                | `^0.18.0`         | `^0.18.0`                                                              |

### Miscellaneous

#### bun-install

[Source](bun-install/action.yml)

Setup [Bun](https://bun.sh) and install dependencies.

1. Runs [oven-sh/setup-bun](https://github.com/oven-sh/setup-bun)
2. Caches bun cache folder
3. Installs dependencies with `bun install <bun-args>`

##### Example

```yaml
- uses: myparcelnl/actions/bun-install@v6
  with:
    bun-version: 1.0.0
```

##### Inputs

| Required | Name          | Description                      | Example         | Default             |
| -------- | ------------- | -------------------------------- | --------------- | ------------------- |
| No       | `bun-version` | The Bun version to install       | `latest`        | `1.0.0`             |
| No       | `bun-args`    | Arguments to pass to bun install | `--no-progress` | `--frozen-lockfile` |

#### bundlewatch

[Source](bundlewatch/action.yml)

Run [BundleWatch] to check the size of your bundles. You will need to provide a BundleWatch token and a configuration.
If you don't pass the `config` input, it will look for the `bundlewatch` key in your `package.json`.
Add `bundlewatch` to the `devDependencies` of your project. The action runs it with `pnpm exec`.

##### Example

```yaml
- uses: myparcelnl/actions/bundlewatch@v6
  with:
    config: .bundlewatch.json
    token: ${{ secrets.BUNDLEWATCH_TOKEN }}
```

##### Inputs

| Required | Name   | Description                          | Example                            | Default |
| -------- | ------ | ------------------------------------ | ---------------------------------- | ------- |
| No       | config | Path to the BundleWatch config file. | `.bundlewatch.json`                | –       |
| Yes      | token  | BundleWatch token to use.            | `${{ secrets.BUNDLEWATCH_TOKEN }}` | –       |

#### create-cache-keys

[Source](create-cache-keys/action.yml)

Create cache keys for use with [actions/cache].

##### Example

```yaml
- uses: myparcelnl/actions/create-cache-keys@v6
  id: keys
  with:
    key: '${{ runner.os }}-composer'
    input: |
      7.4
      ${{ hashFiles('composer.json', 'composer.lock') }}

- uses: actions/cache@v4
  with:
    path: some-path
    key: ${{ steps.keys.outputs.key }} # Linux-composer-7.4-<hash>
    restore-keys: ${{ steps.keys.outputs.restore-keys }} # Linux-composer-7.4-, Linux-composer- (as multiline string)
```

##### Inputs

| Required | Name           | Description                                              | Example    | Default |
| -------- | -------------- | -------------------------------------------------------- | ---------- | ------- |
| Yes      | `key`          | The base key for the cache                               | `composer` | –       |
| No       | `input`        | Input list to use for generating the cache key           | `7.4`      | –       |
| No       | `restore-keys` | Number of restore keys. Set to 0 to disable restore keys | `2`        | `auto`  |

##### Outputs

| Name           | Description                | Example                                   |
| -------------- | -------------------------- | ----------------------------------------- |
| `key`          | The generated cache key    | `composer-7.4-1234567890-bla`             |
| `restore-keys` | The generated restore keys | `composer-7.4-1234567890-\ncomposer-7.4-` |

#### deprecated

[Source](deprecated/action.yml)

Mark something as deprecated. This will add a warning to the workflow run.

##### Example

```yaml
- uses: myparcelnl/actions/deprecated@v6
  with:
    name: 'my-name/my-action'
    replacement: 'my-name/my-new-action'
    reason: 'It is no longer maintained.'
```

##### Inputs

| Required | Name          | Description                             | Example                       | Default |
| -------- | ------------- | --------------------------------------- | ----------------------------- | ------- |
| Yes      | `name`        | Name of the thing to mark as deprecated | `my-name/my-action`           | –       |
| No       | `replacement` | The replacement                         | `my-name/my-new-action`       | –       |
| No       | `reason`      | The reason why it is deprecated         | `It is no longer maintained.` | –       |

#### format-string

[Source](format-string/action.yml)

Format a string. Input should be a string separated by the `input-separator`. If input string is empty, an empty string will be returned. Lines can be sorted and deduplicated. The string that is formatted will be output as `string`.

##### Example

```yaml
- uses: myparcelnl/actions/format-string@v6
  id: format
  with:
    string: |
      no longer
      string
      a
      multiline
    input-separator: '\n'
    output-separator: ' '
    deduplicate: true
    sort: true

- run: echo ${{ steps.format.outputs.string }} // a multiline no longer string
```

**Mode: args**

```yaml
- uses: myparcelnl/actions/format-string@v6
  id: format
  with:
    mode: 'args'
    string: |
      --arg2=value1
      --arg1
      --verbose
      --arg2=override
    input-separator: '\n'
    output-separator: ' '
    deduplicate: true
    sort: true

- run: echo ${{ steps.format.outputs.string }} // --arg1 --arg2=override --verbose
```

##### Inputs

| Required | Name               | Description                                                                     | Example     | Default   |
| -------- | ------------------ | ------------------------------------------------------------------------------- | ----------- | --------- |
| Yes      | `string`           | The string to format. Can be empty or multiple lines.                           | `my string` | –         |
| No       | `input-separator`  | The separator to use when splitting input to multiple lines.                    | `' '`       | `'\n'`    |
| No       | `output-separator` | The separator to use for the generated output string.                           | `','`       | `' '`     |
| No       | `deduplicate`      | Whether to deduplicate the lines before joining. Always done if mode is "args". | `true`      | `false`   |
| No       | `sort`             | Whether to sort the lines before joining.                                       | `true`      | `false`   |
| No       | `mode`             | The mode to use for formatting. Set to "args" to deduplicate key-value pairs.   | `args`      | `default` |

##### Outputs

| Name     | Description           | Example             |
| -------- | --------------------- | ------------------- |
| `string` | The formatted string. | `my string to hash' |

#### hash-string

[Source](hash-string/action.yml)

Hash a string. Input should be a string separated by the `input-separator`. If input string is empty, an empty string will be returned. If input string contains multiple lines (according to the separator) the lines will be sorted, deduplicated and hashed. The string that is hashed will be output as `string`.

##### Example

```yaml
- uses: myparcelnl/actions/hash-string@v6
  id: hash
  with:
    method: 'sha256sum'
    separator: '\n' # default value
    string: |
      my
      multiline
      string

- run: echo ${{ steps.hash.outputs.string }} // multiline my string

- run: echo ${{ steps.hash.outputs.hash }} // bdfe7443bc0ddf3fb21a2c407e876458d04a5931b16259cbd727f7fd6ac4ef3b
```

##### Inputs

| Required | Name        | Description                                                                   | Example     | Default  |
| -------- | ----------- | ----------------------------------------------------------------------------- | ----------- | -------- |
| Yes      | `string`    | The string to hash. Can be empty or multiple lines.                           | `my string` | –        |
| No       | `separator` | The separator to use when splitting input to multiple lines.                  | `' '`       | `'\n'`   |
| No       | `method`    | The hashing method to use.                                                    | `sha256sum` | `md5sum` |
| No       | `mode`      | The mode to use for formatting. Set to "args" to deduplicate key-value pairs. | `args`      | –        |

##### Outputs

| Name     | Description                                         | Example                            |
| -------- | --------------------------------------------------- | ---------------------------------- |
| `hash`   | The hashed string, empty if no string was provided. | `c403c22aac54783366d90df0bbdadc1a` |
| `string` | The string that was hashed.                         | `my string to hash'                |

### Deprecated actions

These actions print a deprecation warning and call their replacement. Use the replacement.

| Action                   | Replacement                               |
| ------------------------ | ----------------------------------------- |
| `build-docker-image-reg` | [build-docker-image](#build-docker-image) |
| `cache-nx`               | [nx-cache](#nx-cache)                     |
| `codecov-action`         | [codecov-coverage](#codecov-coverage)     |
| `update-coverage`        | [codecov-coverage](#codecov-coverage)     |

## App inputs

Many of these actions can use either a GitHub token or a GitHub app. If you want to use a GitHub app, you can pass the `app-id` and `private-key` inputs. The app will then be used to authenticate with GitHub.

##### Inputs

These inputs apply on top of the other inputs of the action that allows for GitHub app authentication.

| Required | Name          | Description                                                                                  | Example                          | Default |
| -------- | ------------- | -------------------------------------------------------------------------------------------- | -------------------------------- | ------- |
| false    | `token`       | GitHub token to use. If passed, takes precedence over the `app-id` and `private-key` inputs. | `${{ secrets.GITHUB_TOKEN }}`    | –       |
| false    | `app-id`      | The app ID of the app.                                                                       | `${{ secrets.APP_ID }}`          | –       |
| false    | `private-key` | The private key of the app.                                                                  | `${{ secrets.APP_PRIVATE_KEY }}` | –       |

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you open an issue or a pull request.

[BundleWatch]: https://bundlewatch.io/
[Codecov]: https://codecov.io
[Github app]: https://docs.github.com/en/developers/apps
[`myparcelnl/php-xd`]: https://github.com/myparcelnl/docker-images/pkgs/container/php-xd
[actions/cache]: https://github.com/actions/cache
[actions/checkout]: https://github.com/actions/checkout
[codecov/codecov-action]: https://github.com/codecov/codecov-action
[aws-setup]: #aws-setup
[composer-install]: #composer-install
[composer-update]: #composer-update
[docker/metadata-action]: https://github.com/docker/metadata-action
[get-github-token]: #get-github-token
[nx-cache]: #nx-cache
[semantic-release]: #semantic-release
[setup-app-credentials]: #setup-app-credentials
[setup-git-credentials]: #setup-git-credentials
