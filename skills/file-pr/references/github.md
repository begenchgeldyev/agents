# GitHub pull requests

## Route and target

- Use the destination repository's PRs, history, and documented branch policy to resolve
  conventions. If none applies, use its live default branch.
- For a fork, query in the base repository and match the head by full repository and branch,
  not branch name alone. On creation, identify the head by owner and branch and supply the
  head repository separately when the interface needs it. Never push to the base just to
  make its branch selector work.

## Title and description

- Follow the repository's PR template and title conventions. Inspect recent merged PRs or
  commit history if the convention is unclear. Write a title that works as a commit subject:
  short, plain, and focused on the outcome. Include the Jira key where conventions expect it.
- Preserve required template sections. Start with the problem and what changes for the
  reader, then give evidence and relevant risk. Without a template, use **Summary** and
  **Evidence**, adding **Merge Risk** when reviewers need to know about rollout, rollback,
  or blast radius.

## Create and verify

- Open a ready-for-review PR so normal review automation runs, unless the user or repository
  policy requires a draft. Verify that state on the live PR.
- If a GraphQL rate limit blocks creation, use the native REST pull-request endpoint if
  available, after confirming the first attempt didn't create a PR. Pass the same head, base,
  title, and body. If access is denied, report the blocker instead of switching credentials.
