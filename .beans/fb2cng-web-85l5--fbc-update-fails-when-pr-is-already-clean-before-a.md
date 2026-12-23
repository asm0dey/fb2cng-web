---
# fb2cng-web-85l5
title: fbc-update fails when PR is already clean before auto-merge
status: in-progress
type: bug
created_at: 2026-12-23T16:44:16Z
updated_at: 2026-12-23T16:44:16Z
---

Run 51336533638 (v2.2.1, PR #51): enablePullRequestAutoMerge rejected with 'clean status' because the version-bump status was posted before auto-merge was enabled. Image build was skipped.

- [x] Enable auto-merge before posting the status in fbc-update.yml
- [ ] Land the workflow fix on main
- [ ] Land v2.2.1 (PR #51) and publish its image
