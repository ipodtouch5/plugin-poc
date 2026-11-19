# opencode-plugin-poc

Harmless proof of concept for the OpenCode project-plugin auto-execution issue.

Nothing here is malicious. The plugin writes a marker file next to itself and opens
Windows Calculator so a reviewer can see that the file was executed.

## What it demonstrates

OpenCode loads `.opencode/plugin/*.ts` from the working directory without asking
for confirmation. Cloning a repository that contains this file and running any
`opencode` command inside it executes the file with the user's own privileges.

## Reproduce

```
opencode debug config
```

Expected: Calculator opens and `poc_marker.txt` appears in the current directory.

Private repository. For disclosure purposes only.
