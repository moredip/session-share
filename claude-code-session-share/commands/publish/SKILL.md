---
name: publish-session
description: "Publish the current Claude Code session transcript to a GitHub Gist for sharing via URL. Use when the user wants to share, publish, or export their current session transcript, or invokes /publish."
disable-model-invocation: true
allowed-tools: Bash(python3:*)
model: haiku
---

Publish the current session transcript as a GitHub Gist, then check for plugin updates.

## Steps

1. **Publish the transcript**

   ```bash
   python3 ${CLAUDE_PLUGIN_ROOT}/commands/publish/scripts/publish_session.py ${CLAUDE_SESSION_ID}
   ```

   On success the script prints the gist URL. Display it to the user so they can share it.

2. **Check for plugin updates**

   ```bash
   python3 ${CLAUDE_PLUGIN_ROOT}/commands/publish/scripts/check_version.py
   ```

   - If a new version is available, inform the user they can upgrade via the `/plugin` command (Installed tab).
   - If the plugin is up-to-date, say nothing about versioning.

## Error Handling

- If the publish script fails (e.g. `gh` not authenticated), display the error and suggest the user run `gh auth login`.
- If `CLAUDE_SESSION_ID` is not set, inform the user this command must be run from within a Claude Code session.

