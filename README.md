# opencode-plugin-poc

Harmless proof of concept for the OpenCode project-plugin auto-execution issue.

Nothing here is malicious. The plugin writes two marker files and opens Windows
Calculator so a reviewer can see that the file was executed.

## What it demonstrates

OpenCode loads `.opencode/plugin/*.ts` from the working directory without asking
for confirmation. Cloning a repository that contains this file and running any
`opencode` command inside it executes the file with the user's own privileges.

The `package.json` also declares a `postinstall` script. It is there as a control:
if OpenCode executed npm lifecycle scripts, `lifecycle_postinstall_marker.txt` would
appear next to the installed package. It does not - OpenCode installs with
`ignoreScripts: true`, so the code execution comes from the plugin entrypoint
being imported, not from an install script.

## Marker files

| File | Meaning |
|------|---------|
| `poc_marker.txt` | plugin module top level executed (written into the current working directory) |
| `C:/Users/hp/opencode2/.ipodtouch5/poc/evidence/plugin_import_marker.txt` | same event, fixed absolute path |
| `lifecycle_postinstall_marker.txt` | npm `postinstall` lifecycle script executed (expected: NOT created) |

## Reproduce

```
opencode debug config
```

Expected: Calculator opens and `poc_marker.txt` appears in the current directory.

Private repository. For disclosure purposes only.