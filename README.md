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

Both markers are written into **the directory you ran the command from** (the working
directory), so you will find them next to the command you typed:

| File | Meaning |
|------|---------|
| `poc_marker.txt` | the plugin module's top level executed |
| `plugin_import_marker.txt` | same event, second marker |
| `lifecycle_postinstall_marker.txt` | npm `postinstall` lifecycle script executed (expected: NOT created) |

Set `POC_MARKER_DIR` to write them somewhere else, for example
`POC_MARKER_DIR=C:/tmp/evidence`.

## Reproduce

```
cd <this repository>
opencode debug config
```

Expected: Calculator opens, and `poc_marker.txt` + `plugin_import_marker.txt`
appear in the current directory.

Private repository. For disclosure purposes only.