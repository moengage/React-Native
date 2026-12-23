# Release Process

- While working on a feature, add the changelog entry to the **pending block at
  the very top** of the module's `CHANGELOG.md`. The release automation only
  reads entries between a `## Release Version` header and the next `#` header —
  a tagged entry without this block is invisible and the module is **silently
  skipped** from the release:

  ```markdown
  # Release Date

  ## Release Version

  - iOS
    - [minor] What changed on iOS
  - Android
    - [patch] What changed on Android
  ```

  Format rules (enforced in CI by `.github/scripts/validate-changelogs.js`):
  - Valid tags: `[major]`, `[minor]`, `[patch]` (lowercase; `[NA]` for
    entries that alone should not trigger a release).
  - **No colon after the tag** — the release strips the literal `" [minor]"`,
    so `- [minor] : Text` would be published as `- : Text`. Write
    `- [minor] Text`.
  - Grouping bullets (`- iOS`, `- Android`, or any bullet with nested content
    such as `- Deprecated API` above a table) carry no tag; put the tag on the
    nested entry lines. Non-bullet continuation lines (e.g. table rows `| … |`)
    are not tagged either.
  - The literal words `Release Date` / `Release Version` are replaced with the
    actual date and version by the release workflow — don't fill them in.
- Merge the feature / bug fixes branches into development
- Update the peer dependencies for [applicable packages](sdk) if major release is planned
- Trigger the **React-Native Release** workflow in the private
  [`moengage/sdk-automation-scripts`](https://github.com/moengage/sdk-automation-scripts/actions)
  repo (from its `master`; it releases this repo's `development`). Once it finishes, it starts
  this repo's **Publish to NPM** workflow, waits for it, then tags and creates the GitHub releases.
