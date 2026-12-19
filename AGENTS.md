# assets contributor guide

The [README](README.md) describes the asset directories. Keep published paths and filename case stable for consumers. Package documentation under `node_modules/` belongs to the respective packages.

## Branches and reviews

- For a new change, branch from the current `main`. Use a type and a short description of the work, such as `fix/handle-expired-invites`. If your tool requires its own prefix, keep the task in the name, for example `claude/fix-expired-invites`. Continue an existing PR on its head branch.
- As author, run the relevant checks and open a PR to `main`. Describe the change and the results. Follow the Codex review of the current head. If one has not started, post `@codex review` on the PR. When acting only as reviewer, report findings on the existing PR.
- While the session is active, read the review summary, inline threads and CI results. Fix actionable findings on the same branch, explain any remaining disagreements, rerun checks and request review after each push. Verify the reviewed commit SHA. If review is unavailable or two rounds of fixes leave an issue unresolved, send the owner the PR link and explain what needs a decision.
- Merge through the PR once checks pass and the owner approves the reviewed head. If the owner authored the PR, they can merge it or explicitly authorize that commit subject to repository protections. A new commit needs fresh review and approval.
