# scoop-bucket

A [Scoop](https://scoop.sh) bucket for kanywst's tools.

```powershell
scoop bucket add kanywst https://github.com/kanywst/scoop-bucket
scoop install kanywst/y509
```

## Manifests

| Tool | |
| :--- | :--- |
| [agentroi](https://github.com/kanywst/agentroi) | Prices your local AI coding-agent logs at API rates and divides by what you pay for the subscription. |
| [kwangmyong](https://github.com/kanywst/kwangmyong) | Finds your own identity leaking from git repositories and GitHub. |
| [opa-authzen-plugin](https://github.com/dyokto/opa-authzen-plugin) | OPA extended with the OpenID AuthZEN Authorization API 1.0. x64 only. |
| [prpr](https://github.com/kanywst/prpr) | Terminal dashboard for the open GitHub pull requests you can see, across your account and every org you belong to. |
| [rapg](https://github.com/kanywst/rapg) | **Deprecated** (2026-09-29); repository archived on 2026-11-08, so no further releases. The manifest stays in `deprecated/` (Scoop's convention for retired apps), so existing installs keep resolving. Local-first secret manager for the AI-agent era. Keeps API keys out of `.env` files and out of your agent transcripts. |
| [whosent](https://github.com/dyokto/whosent) | **Deprecated** (2026-12-27, repository archived). The manifest stays in `deprecated/`, so existing installs keep resolving. TUI for delegation chains (JWT token exchange, Biscuit, UCAN, macaroons): who sent this agent, how authority narrows hop by hop, and where trust breaks. |
| [y509](https://github.com/dyokto/y509) | TUI for X.509 certificate chains. Verifies trust, and catches the missing intermediates and bad ordering that break curl but not browsers. |

## How this stays current

`Excavator` runs every four hours, follows each manifest's `checkver` and `autoupdate`, and commits a new version when upstream publishes one. It computes the hash from the archive it downloads, so no hash is ever copied by hand. `CI` runs the Scoop bucket test suite, including `bin/checkhashes.ps1`, on every push.
