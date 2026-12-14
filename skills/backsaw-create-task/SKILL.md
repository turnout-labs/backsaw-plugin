---
name: backsaw-create-task
description: Delegate a requested code change to a Backsaw project and track its pull request. Use when someone asks to hand off, delegate or queue a change for Backsaw rather than make it here.
---

Use list_projects to resolve the project and list_repositories to confirm the repository and available lanes. Ask if the target is ambiguous.

For each requested change, call create_task once with a short title and self-contained details. Include the goal, relevant files, constraints and acceptance tests. The coding agent cannot see this chat. Leave optional settings at their defaults unless requested.

Return the key and link. Use get_task with the returned id to check progress. If creation times out, check list_tasks before trying again to avoid duplicates.
