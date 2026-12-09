# Windows runner probe

This public repository contains only GitHub Actions workflows used to check
Windows runner behavior. No project source, binaries, or release assets are
stored here.

## Workflows

| Workflow | State | Purpose |
|---|---|---|
| `windows-runner-probe.yml` | active | Prints the hosted runner's hardware identity. Runs without secrets. |
| `windows-loader-login-test.yml` | disabled | Previously validated test template. Fetches a release from a private repository at runtime and performs one login on hosted Windows hardware. |
| `windows-loader-control-test.yml` | disabled | Native-hardware negative control for the same test. |

The loader test workflows are disabled and their repository secrets were
removed after the cross-hardware validation. To re-enable them, add a
fine-grained token limited to reading the private release plus the loader
credentials, then enable the workflow. Identity values and credentials are
sanitized before they reach the run log.

## Validation record

- Login with the portable runtime hook: **success** — `.dat` written, brand
  stub hit once, login accepted by the server.
- Same runner without the hook: **rejected** — `HWID don't match!`.
- The only difference between the two runs was the runtime hook.

Run links are kept in the Actions history.
