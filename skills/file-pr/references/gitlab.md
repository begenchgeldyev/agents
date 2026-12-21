# GitLab merge requests

## Route and target

- Check the destination project's documented branch policy. When it doesn't specify a
  target, prefer `develop` if it exists there, then `main`, then the project's live default.
- Match open MRs by source project ID and branch in the destination project. For a fork,
  explicitly set both source and target projects and branches; a matching branch name
  alone is not enough.

## Title and description

- Use `KEY: concise outcome` with a verified Jira key; otherwise use just the outcome.
  Leave the key unquoted in the title for Jira linking. No separate Jira section is needed.
- Write concise Russian prose with exact technical identifiers. Use these sections in order:

  | Heading | Content |
  | --- | --- |
  | `## Суть` | Problem and outcome. |
  | `## Подтверждение` | Checks and shareable evidence; use `**Было:**` and `**Стало:**` for meaningful before/after comparisons. |
  | `## Риск слияния` | `**Обратимость:**` (one-way or two-way, in Russian) and `**Радиус поражения:**` (what can be affected). |

- Put every Jira-shaped token in the body in backticks, including actual keys and labels
  such as `UTF-8`, so GitLab doesn't create accidental issue links. Pass the body literally
  through the native tool so its Markdown is preserved.

## Create and verify

- Follow user instructions and project policy for assignee, squash on merge, and source
  branch removal on merge. Where policy leaves these choices open, assign the authenticated
  user by verified username or ID and enable squash and source removal for a disposable
  feature branch. Leave shared or protected branches in place. Setting removal on merge
  does not authorize deleting the branch now.
- Verify the live MR's assignee, squash, and source removal settings against policy. On
  failed authentication or denied permissions, report the blocker; don't work around access.
