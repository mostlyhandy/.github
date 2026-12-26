# Contributing to Mostly Handy

I’m Kai. I build these apps to solve problems I run into, and I share them so other people can use them too. I decide what goes into each app and what I can keep supporting. A clear report from someone who uses the app is especially helpful.

## Where to start

| What you have | Where it goes |
| --- | --- |
| A crash, regression, accessibility barrier or reproducible slowdown | Search the app’s issues, then use **New issue → Bug report**. |
| A small fix for a confirmed problem, typo or broken instruction | Open a focused pull request. Link an existing issue if there is one. |
| A larger fix that needs design work | File an issue first and agree on scope with me before writing code. |
| A feature, redesign, new platform or major refactor | Start in [Ideas](https://github.com/orgs/mostlyhandy/discussions/categories/ideas). Wait for an explicit invitation before opening a PR. |
| A question about using an app | Ask in [Q&A](https://github.com/orgs/mostlyhandy/discussions/categories/q-a). |
| A suspected security problem | Follow the [private reporting guide](https://github.com/mostlyhandy/.github/blob/main/SECURITY.md). |

Search open and closed issues and PRs first. If someone has already proposed a fix, trying it and sharing your result can be more useful than another implementation. Use made-up examples and remove personal information from screenshots and logs.

## Sending a change

1. Fork the app repo, branch from its current default branch and follow the app’s README and contributor notes.
2. Solve one problem. Leave unrelated cleanup, formatting and dependency upgrades for another change.
3. Reproduce the problem before your fix. Add a regression test where practical, run the relevant project checks and repeat the original steps.
4. Describe what you saw before and after, what you tested and what you couldn’t check. For a visible change, include a screenshot or short recording when practical.

For example, “I checked off my camera, closed the app, reopened it offline and saw the checkmark disappear. With this change it stayed checked on Safari 26” gives me a way to verify the fix.

AI-assisted work is welcome. Say which tools helped, what they did and how you verified the result. You’re responsible for every change you submit, including generated code. Please only submit material you have the right to contribute under the project’s license.

I maintain these projects in my spare time. I may close a proposal that falls outside the scope of the app, and I can’t promise a response time, review or merge. Please follow the [code of conduct](https://github.com/mostlyhandy/.github/blob/main/CODE_OF_CONDUCT.md).
