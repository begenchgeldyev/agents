---
name: file-pr
description: >-
  File, open, or create a GitHub pull request (PR) or GitLab merge request (MR).
  Also use for «создай PR», «открой пул-реквест», «создай MR», «открой МР»,
  «сделай мёрж-реквест», «залей ветку в develop» (when requesting an MR),
  or a request that mentions create-mr or /create-mr as the filing workflow.
---

# File a PR or MR

Open one review request from the current branch. Stop at filing: never merge or enable auto-merge.

1. **Identify the route.** Reuse the established worktree, goal, repository, branch, and
   evidence when they still apply. Read the current branch and remote configuration. Resolve
   the host, the actual push remote and source repository, and the destination repository
   independently. Check the push URL, tracking configuration, and fork relationship; don't
   assume `origin` is either repository. Stop if the source is detached or the route is ambiguous.
   For a GitHub destination, load [GitHub](references/github.md); for GitLab, load
   [GitLab](references/gitlab.md). Read only the matching reference. Stop on an unsupported host.
2. **Refresh live state.** Use available native tools (integration, CLI, or API). Verify the
   authenticated account and access on the resolved host, refresh both repositories' relevant
   refs, and check branch status, working tree, and upstream. Query open requests in the
   destination by full source repository and branch, including requests to other targets.
   Stop if auth, access, or the preflight checks cannot be verified; report what is missing.
3. **Resolve the target and duplicates.** In order: user-specified target, target of an existing
   open request for this source, repository convention (see platform reference), then the
   destination's unambiguous default. Verify the target exists and is not the same
   repository-and-branch pair as the source. If exactly one request is open and matches the
   target, return its live URL without pushing or editing. If open requests conflict or the
   target is unresolved, report the conflict and ask rather than retargeting or creating
   another request.
4. **Review what would be filed.** Inspect the commits and merge-base diff from the refreshed
   target to local HEAD. Stop if the source is the repository's default or a protected
   branch, or if the diff is empty, unrelated, or unsafe to publish. Warn about staged,
   unstaged, or untracked changes that won't be included; don't commit them. Verify the Jira
   key from the user or branch/commit context; omit it if none is supported. Draft a concise
   title and body: problem, outcome, and verified evidence for these changes. Link shareable
   checks or artifacts, include relevant before/after evidence and merge risk, and state what
   wasn't verified. Use the platform format. Check commits, diff, title, body, quotes, and
   attachments for secrets or private details. Keep AI, model, and agent attribution out.
5. **Publish the reviewed branch.** Skip the push if the source branch already points to the
   reviewed commit. Otherwise push that commit to the verified source repository and branch
   only if it creates the branch or fast-forwards it. Stop if the local branch is behind or
   diverged, or the push is rejected. Never force-push, rewrite history, or silently reconcile.
   Verify the remote head matches the reviewed commit before filing.
6. **Create and verify.** Recheck for open requests and apply the same duplicate rule before
   creating. If creation returns an uncertain result, query live state before retrying or
   changing tools. Read the live request and confirm it is open with the expected source,
   head, target, and platform settings.
   Report what was created or reused, any material caveat, and put the verified URL last.
   If filing could not be confirmed, say so and report whether the branch was pushed.
