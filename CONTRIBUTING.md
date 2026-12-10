# Contributing

## Rules

- **Every pull request has a GitHub issue.** Search the existing issues first. When no
  issue exists, open one, and then link it in the pull request with `Fixes #123`. The issue
  is where we agree on the problem before somebody reviews a solution.
- **Create your branch from `main`.** When the problem occurs only in an older major
  version, create the branch from the branch of that version, such as `2.x`, and open the
  pull request against that branch.
- **The title of the pull request is a [conventional commit]**, such as
  `fix(pr-label-by-review): fix the label of an approved pull request`. We squash a pull
  request into one commit. The release tooling reads the title to make the release and the
  changelog.
- **Run the tests before you open the pull request.** A pull request with a failed test is
  not reviewed.

## Set up the project

You need Node.js and pnpm. `engines` and `devEngines` in `package.json` set the versions.
Do not use Volta. Its `yarn` does not go through corepack, so the `packageManager` field
in `package.json` does not stop it.

```shell
pnpm install
```

The pre-commit hook runs `lint-staged`. `lint-staged` in `package.json` lists what it does
for each file type.

`.claude/settings.json` turns on the Claude Code plugin `external-integrations-basekit` for
MyParcel developers. Only they can read the repository that holds it. For everyone else,
Claude Code cannot load the plugin and works without it.

## Change an action

An action is a folder with an `action.yml`. Users call it as
`myparcelnl/actions/<folder>@v6`, and the actions in this repository call each other in the
same way.

An action with an `index.ts` runs JavaScript. After you change a `.ts` file of an action,
or `private/build.ts`, run these commands, and commit the changed `dist/` files with your
change:

```shell
pnpm compile
pnpm build
```

`pnpm compile` builds `dist/build.js` from `private/build.ts`. `pnpm build` runs that file:
it compiles the `index.ts` of each action to `dist/index.mjs` in the folder of that action.

## Run the tests

```shell
pnpm vitest run --coverage
```

The tests are the `*.spec.ts` files next to the source.

[conventional commit]: https://www.conventionalcommits.org/en/v1.0.0/#summary
