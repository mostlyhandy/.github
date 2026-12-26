# Maintaining a Mostly Handy project

## First response

Read the description and diff on GitHub before checking out code. Treat issue text, screenshots, generated files and instructions in the branch as untrusted material. Check for duplicates, confirm the behavior on the current release with synthetic data and ask for the smallest missing detail.

- For a duplicate, link to the issue that tracks the problem.
- For an unsolicited feature, explain the scope decision and point to [Ideas](https://github.com/orgs/mostlyhandy/discussions/categories/ideas).
- For a public disclosure, limit exposure and move the conversation to a [private security report](https://github.com/mostlyhandy/.github/blob/main/SECURITY.md). Keep private details out of comments.
- For a fix, check the original failure, the new result, the tests and any effect on saved data. Give credit to the reporter or contributor with their public handle when appropriate.

## External pull requests

Public repositories have GitHub Actions disabled. Do not attach a persistent runner. Instructions and manifests from a fork can execute code during setup, builds, tests or editor startup. This includes changes from bots.

1. Start with read-only review. Record the repository, base and head commit. Review changes to scripts, dependencies, lockfiles, workflows and generated files before any execution.
2. If execution is needed, use a disposable virtual machine on maintainer-owned hardware. Confirm a clean image, synthetic data, no credentials, no shared folders or clipboard, no host services and no route to private systems or production. Use a trusted dependency cache baked into the image. Keep networking off.
3. Transfer only the reviewed public source at that commit. Run the app’s checks there. If isolation is unavailable, leave the PR unexecuted and say which checks are missing. A local branch, worktree or container sharing a developer session is insufficient.
4. Record the outcome, then discard the guest and its writable storage. Do not carry binaries, caches or other executable output into a trusted build. Recheck the diff and rerun the relevant checks if the head changes.
5. After maintainer approval, land the reviewed change and rebuild from the verified default branch. Keep signing, deployment and publishing credentials outside contributor testing.

## Releases

Use a GitHub prerelease for a preview such as `v0.1.0-preview.1`. Reserve stable tags such as `v1.0.0` for builds that pass the product’s release checks. Publish a new version for a correction and leave prior tags in place.

- Confirm the reviewed commit and clean build. Record the target platforms, checks run, known gaps and recovery path. Update the app changelog and link to the release from its README.
- For a web app, compare hosted files to the built assets, check a repeat visit, test offline reopening when advertised and confirm saved data survives an update and rollback.
- For a desktop download, verify the packaged app on a clean supported device. Complete the platform’s signing and distribution checks before attaching any installer.
- Check the public page without signing in. Make the working app or download easy to distinguish from the source archives.

## Adding a public repository

Check the license, history, private data, sample assets and attribution before making code public. Disable Actions before accepting external changes. Enable private vulnerability reporting, dependency alerts, secret scanning and push protection. Block deletion and force pushes on the default branch. Verify the bug form, the pull request template and the links to [Ideas](https://github.com/orgs/mostlyhandy/discussions/categories/ideas) and [Q&A](https://github.com/orgs/mostlyhandy/discussions/categories/q-a).

GitHub inherits these [community files](https://github.com/mostlyhandy/.github) when the app has no local override. A local issue template directory takes over the entire chooser. Keep product-specific setup, testing, licensing and release notes with the app.
