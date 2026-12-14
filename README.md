# Backsaw for Claude

Hand code changes to [Backsaw](https://backsaw.app)'s coding agents from Claude, then follow each task through to a reviewed pull request.

## Install

In Claude Code:

```
/plugin install backsaw --marketplace turnout-labs/backsaw-plugin
```

The plugin adds Backsaw's MCP server (`https://backsaw.app/mcp`) and two skills. The first time Claude calls a Backsaw tool, it opens Backsaw's sign-in in your browser. Run `/mcp` to sign in ahead of time or to sign out.

To check it works without starting a task, ask: "Which Backsaw projects can I access?"

## What it does

- **backsaw-create-task**: turns a requested change into a Backsaw task for a connected repository and returns its link.
- **backsaw-review-tasks**: summarises what needs your input, what is running and which pull requests are ready.

Tools read your projects, start tasks, reply to tasks and retry them. None merges, deletes or changes billing or account settings.

## Links

- [Privacy](https://backsaw.app/privacy)
- [Terms](https://backsaw.app/terms)
- [Support](https://backsaw.app/support)
