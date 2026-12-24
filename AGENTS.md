# GitHub Actions agent instructions

## Project context and contribution rules

- Read `README.md` for what this project does and who uses it.
- Read `CONTRIBUTING.md` before you change a file, open an issue or open a pull request.
  Follow every rule and workflow that it defines, also for code and development.
  Developers and agents follow the same rules. This file repeats only what agents often break.
- Follow the coding standards that the repository configures, such as its ESLint and
  Prettier configs. Where no config enforces a standard, follow the existing style of the
  code. A change in another style hides the real change in the diff.

### MyParcel stack

Workflows of other MyParcel repositories use these actions. It is a breaking change to remove
or rename an action, an input or an output, to add a required input, or to change a default or
what an existing input does.

| Repository                                                                | What this project uses it for                      |
| ------------------------------------------------------------------------- | -------------------------------------------------- |
| [`myparcelnl/docker-images`](https://github.com/myparcelnl/docker-images) | The image that the PHP actions run in              |
| [`myparcelnl/js-pdk`](https://github.com/myparcelnl/js-pdk)               | Most `pdk-*` actions run its `pdk-builder` command |

## Writing

- Use US English for everything in the repository: code, comments, commits, pull requests
  and GitHub issues. The maintainers and the external developers share this one language.
  An external developer can write an issue in Dutch.
- Write in simple language that is easy to understand: one idea per sentence, simple
  tenses, no filler. Not every reader is a native speaker. Consider Simplified Technical
  English (ASD-STE100) for this purpose.
- Use existing names from the code and the API. A reader searches for an invented name and
  finds nothing.

## Documentation

- `README.md`: usage of each action, for a person who uses it in a workflow.
- `CONTRIBUTING.md`: what a developer or an agent must know to set up and contribute code.
- `docs/`: what is too long for `CONTRIBUTING.md`, for the same developer or agent.
- `AGENTS.md`: rules that only agents need or often break, and context they cannot look up.

## Issues

- Search the open and the closed issues before you open one. A duplicate splits the
  discussion, and a maintainer must close it by hand.
- Prefer a comment on an existing issue to a new issue.
- Open a new issue with an issue form from `.github/ISSUE_TEMPLATE/` of this repository.
  When this repository has none, use the forms of the organization in
  [`myparcelnl/.github`](https://github.com/myparcelnl/.github/tree/main/.github/ISSUE_TEMPLATE).
  The maintainers need the fields of the form to reproduce the problem.
- Refer to each related issue in a new issue, so that a maintainer sees the full problem.
- Never put a credential or customer data in an issue. Every issue is public.
- Keep an issue small: one problem or one request per issue. An issue with two problems
  cannot be closed by one pull request.
- Write only what a maintainer needs to understand or reproduce the problem. Do not add a
  summary of what you did, and do not repeat the question. A maintainer reads every line.
- When a problem can only be reproduced with data that must not be in an issue, such as
  the data of an account or a shipment, do not open an issue. Refer the person to
  <https://developer.myparcel.com/contact.html>. Support can see that data, and the
  maintainers of this repository cannot.

## Pull requests

- Before you write code, search for related issues and for open pull requests that change
  the same code, fully or partly. Link each one in the pull request. Two pull requests for
  the same code cannot both be merged.
- When the person who wants the change is not a developer, do not open a pull request.
  Open an issue. A pull request needs a person who can test the change and answer the
  review.
- Write the body with the pull request template of this repository. When this repository
  has none, GitHub uses the template of the organization. The GraphQL field
  `Repository.pullRequestTemplates` returns the template that applies. The template gives
  the reviewer each pull request in the same order.
- When the change breaks code that uses this project, end the body with `BREAKING CHANGE:`
  and what breaks. Put nothing below it: all text after it goes in the changelog. Check the
  release config first: use a type that makes a major release and shows in the changelog.
- Keep a pull request small: one change per pull request, and nothing outside the scope of
  its issue. A reviewer cannot approve a change that the issue does not ask for.
- Put pull requests that build on each other in a GitHub stack with
  [`gh stack`](https://gh.io/stacks), so that the reviewer sees the order. A stack does not
  work from a fork: there, name the other pull request in a `Depends on <url>` line.

## AI disclaimer

Required on every GitHub issue and every pull request when an AI agent wrote a part of it.
The maintainers review text from an agent in a different way than text from a person. The
disclaimer says that an AI agent wrote it, which parts a person wrote, and if a person
reviewed it. Put it as the last block of an issue. In a pull request, put it below the
references and above `BREAKING CHANGE:`.

```
> [!NOTE]
> An AI agent wrote this pull request. A person wrote the "Installation" section by hand. A person reviewed the changes.
```

Without a review, write "No person has reviewed the changes yet."

Add no other line that says an AI tool made the text, such as a "Generated with" line of
your tool. This disclaimer already says it, with more detail.
