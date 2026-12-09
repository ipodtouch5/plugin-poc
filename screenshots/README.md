# Screenshots for the OpenCode repository-plugin advisory

These are the screenshots referenced by the security advisory report. They are plain
screenshots of the published npm binary (opencode-ai@1.19.6) running on Windows.

| file | what it shows |
|---|---|
| `01-config-plugin-directory-scan.png` | the configuration plugin directory scan (`packages/opencode/src/config/plugin.ts`) |
| `02-loader-resolves-the-spec.png` | the loader resolving the plugin spec |
| `03-loader-imports-the-module.png` | the loader importing the resolved module |
| `04-npm-resolves-the-git-spec.png` | npm resolving the `git+` spec by cloning |
| `05-poc-repository.png` | the proof-of-concept repository |
| `06-published-binary.png` | the published opencode-ai@1.19.6 binary |
| `07-cloned-poc-repository.png` | the cloned proof-of-concept repository |
| `08-trigger-calc.gif` | the trigger: the plugin module executes and Calculator opens |
| `09-scope-local.png` | `opencode debug config` output showing the plugin marked as `"scope": "local"` |
| `10-marker-files.png` | the marker files written by the plugin |
| `11-public-remote-repository.png` | the proof-of-concept repository set to Public |
| `12-remote-spec-debug-config.png` | `opencode debug config` with the remote git spec in the configuration |
| `13-remote-spec-output.png` | the output of the same command, the plugin ran before the configuration was printed |
