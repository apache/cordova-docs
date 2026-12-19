---
layout: contribute
title: Apache Cordova Contribute Guidelines
---

# Contributor Guidelines

Thanks for helping to improve Cordova! This page provides a general guide on making contributions to Cordova. If you can't find something on this page, please feel free to contact the [dev mailing list](https://cordova.apache.org/contact) or ask questions on the [Cordova Slack](https://s.apache.org/cordova-slack).

## Prerequisites

Before contributing to Apache Cordova, it is recommended that you join the [mailing list](https://cordova.apache.org/contact/) and send a brief introduction of yourself.

## ASF Contribution Requirements

Cordova is an Apache Software Foundation project. These requirements apply to code, tests, documentation, and images, including contributions prepared with generative AI.

### Rights and Third-Party Material

- You must have the right to submit your contribution for distribution under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Obtain any necessary permission from your employer or another rights holder.
- Identify material that is not your original work, including copied or adapted content, and provide its source, license, and any required permissions. Follow the [ASF Third-Party License Policy](https://www.apache.org/legal/resolved.html); material being publicly accessible does not by itself permit reuse.
- Follow the [ASF Source Header and Copyright Notice Policy](https://www.apache.org/legal/src-headers.html). Add the appropriate ASF header to new project source files where required. Preserve third-party license and copyright notices; do not replace them with ASF headers. Update `LICENSE` and `NOTICE` when required by the material's license and ASF policy.

### Contributor License Agreements

Under the [ASF Contributor Agreements policy](https://www.apache.org/licenses/contributor-agreements.html), small contributions are made under section 5 of the Apache License 2.0. Project maintainers and contributors of large contributions must submit an Individual Contributor License Agreement (ICLA); an ICLA must be on file before commit rights are granted. A signed ICLA is not a blanket prerequisite for every small pull request. Consult the maintainers if you are unsure which agreement applies to your contribution.

### Generative AI

Follow the [ASF Generative Tooling Guidance](https://www.apache.org/legal/generative-tooling.html):

- Check that the tool's terms permit contributing its output under Apache-2.0 without restrictions inconsistent with the Open Source Definition.
- Review output for third-party material and licensing. Use available similarity information or scanning results; an AI attribution does not replace permission or license compliance.
- You remain responsible for reviewing and testing the contribution. The same rules apply to generated documentation and images.
- If you later discover incompatible material, notify the maintainers and follow the ASF guidance for notifying the Foundation.

For public-facing AI-generated text, such as announcements or release notes, the ASF guidance calls for human review and responsibility before publication, or an explicit AI-generated label when published without review.

For commit attribution and PR disclosure, see [AI Assistance](#ai-assistance). The ASF recommends attribution trailers; the distinction below is a convention used by these guidelines, not an additional ASF legal requirement.

## Working with Issues
Issues for all Apache Cordova components are on [GitHub](https://github.com/apache/cordova). When reporting issues, please follow [these guidelines](./issues.html).

#### Claiming Issues

If you find an issue that you would like to work on, you can ask to claim it; please leave a comment indicating your intention and a committer will assign it to you. If it is clear that an issue is not being worked on, feel free to work on it yourself (but please comment first to let the assignee know).

## Submitting Code

You can submit code by submitting a pull request at one of the Apache Github mirrors at `github.com/apache/<repo name>`.

#### Making Pull requests

The workflow for creating pull requests on Github generally follows these steps:

1. [Open an issue](./issues.html) if one has not already been created (optional)
2. [Create a local fork](https://help.github.com/articles/fork-a-repo/) of the appropriate Cordova repository
3. In your local fork, create a branch dedicated to the issue you are working on
4. Push your commits to this branch
5. [Squash](https://www.git-scm.com/book/en/v2/Git-Tools-Rewriting-History#Squashing-Commits) these commits into one single commit (see the section below regarding commit messages)
6. [Create a pull request](https://help.github.com/articles/using-pull-requests/) on the Cordova repository
7. Ask for code review

Use the [commit message format below](#git-commit-messages) for the pull request title as well. Link related issues in the pull request description, using a closing keyword only when the change resolves the issue. For more help on Git, see the [Git documentation](https://git-scm.com/doc).

#### Code review

However you submit code, you should always call out a reviewer to look at and merge your code. GitHub helpfully suggests possible reviewers whom you can add, or you can send a mail out to the [dev mailing list](https://cordova.apache.org/contact) with a link to the pull request.

## Testing your code

You are responsible for testing your changes and correcting any problems before submitting a pull request. Testing includes both verifying the functionality added/touched, and running the test suites to verify there are no regressions.

When we say "run the test suites" this includes:
* All automated tests in cordova-mobilespec
* Manual tests in cordova-mobilespec that might be affected by the change
* `npm test` for JS linting
* Any platform-specific unit tests
    * `cordova-android: npm run test-build`
    * `cordova-ios:  npm test`
    * `cordova-js: jake test`
    * `cordova-plugman: npm test`

Please add a comment in the issue about what testing you did with your change so a committer can understand what testing was done before they merge it in.

#### Adding tests

If possible, please include tests that validate your changes and catch any future regressions. Most repositories have a `tests/` directory that includes the tests for that component.

## Git Commit Messages

Cordova uses [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) to make commit messages easier to understand and to organize release notes. Write the subject in English using this format:

```text
type(scope)!: description
```

The type and description are required. The scope and the breaking-change marker (`!`) are optional. Do not put spaces before the scope or colon; put one space after the colon.

### Types

Choose the type that describes the purpose of the change:

| Type | Purpose |
| :--- | :------ |
| `feat` | Add a feature or capability. |
| `fix` | Correct faulty behavior. |
| `docs` | Change documentation only. |
| `test` | Add, correct, reorganize, or remove tests. |
| `refactor` | Restructure code without an intended behavior change. |
| `perf` | Improve performance. |
| `style` | Change formatting without changing behavior. |
| `chore` | Perform maintenance, such as dependency updates or preparing a development version. |
| `ci` | Change continuous integration workflows or automation. |
| `build` | Change build tooling or packaging. |
| `release` | Prepare a release version and its release notes. |
| `revert` | Revert an earlier change. |

A bug fix with regression tests is still a `fix`; use `test` for changes limited to tests or test infrastructure. Use a scope such as `chore(deps)` or `chore(deps-dev)` to identify dependency updates.

### Scope and Description

Use a scope when it helps identify the affected platform or component, for example `android`, `ios`, `webview`, or `deps`. Keep scope names consistent with the repository. An issue number is not a scope.

Describe what changes with a concise imperative phrase, such as `add`, `preserve`, `remove`, or `reject`. Start the description with a lowercase word unless an API name or proper noun requires capitalization, and omit the final period. Aim for about 50 characters in the subject, while retaining enough detail to identify the change. Put additional context in the body.

Examples:

```text
fix(ios): preserve notification presentation options
feat(android): support channel groups
test: cover missing resource files
docs: clarify installation instructions
chore(deps-dev): update test dependencies
ci: update the supported Node.js matrix
```

### Breaking Changes

Place `!` immediately before the colon for a change that breaks compatibility, for example `fix!: ...` or `fix(ios)!: ...`. The marker is not a measure of a bug's severity. Any type can be breaking, including changes that remove an API, change an existing contract, or raise a supported platform or runtime requirement.

Conventional Commits also allows a `BREAKING CHANGE: ...` footer instead of, or in addition to, `!`. Explain the compatibility impact and how users should migrate. For example:

```text
feat(api)!: remove callback support

BREAKING CHANGE: Operation methods now return Promises. Replace callback
arguments with await and try/catch.
```

Without a breaking change, `fix` normally corresponds to a patch release and `feat` to a minor release. A breaking change normally requires a major release, regardless of its type.

### Body and References

Use the body to explain what changed and why when the subject is not sufficient. Separate the subject, body, and footers with blank lines. Wrap prose at about 72 characters where practical.

Reference related issues in the body or a footer such as `Refs: #1234`. Use a closing keyword, such as `Closes: #1234`, only when the change resolves the issue. When reverting a change, identify the reverted commit and explain the reason in the body.

```text
fix(ios): complete notification callbacks once

Keep local notification handling separate from the push delegate so
that each request is completed once.

Refs: #1234
```

Use the same subject format for pull request titles. When a pull request is squash-merged, review the final commit message so that its subject, explanation, references, and any contribution trailers accurately describe the merged change.

### AI Assistance

The ASF recommends recording generative tooling in commit trailers. Use `Generated-by:` for wholly AI-created changes and `Co-authored-by:` for changes containing both human and AI contributions. Human prompting, review, testing, or approval alone does not change a wholly AI-created contribution into a mixed contribution.

Record the actual tool and model together, adding the tool version when known. For example, when GPT-6.1 Sol was used:

```text
Generated-by: Codex (GPT-6.1 Sol)
```

or, for mixed human and AI contributions:

```text
Co-authored-by: Codex (GPT-6.1 Sol)
```

Put attribution trailers in the footer block after a blank line. Use the actual model for the contribution; do not copy the example's model label or invent an unknown version. Preserve attribution when squashing commits.

In the PR description, also identify the tool and model and briefly describe the AI assistance. A trailer does not replace the human contributor's responsibility for the submitted work.
