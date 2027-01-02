<img src="assets/logo.svg" alt="A pelican with a red bucket in its bill" width="150" align="right">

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
| [rapg](https://github.com/kanywst/rapg) | **Deprecated** (2026-09-29, repository archived). The manifest is in `deprecated/`, so existing installs keep resolving. Secret manager that keeps API keys out of `.env` files and agent transcripts. |
| [whosent](https://github.com/dyokto/whosent) | **Deprecated** (2026-12-27, repository archived). The manifest is in `deprecated/`, so existing installs keep resolving. TUI for delegation chains (JWT token exchange, Biscuit, UCAN, macaroons). |
| [y509](https://github.com/dyokto/y509) | TUI for X.509 certificate chains. Verifies trust and finds missing intermediates and wrong order. |

## Updates

`Excavator` runs every four hours and commits new upstream versions. It computes each hash from the archive it downloads. `CI` runs the Scoop bucket tests on every push.

## License

[MIT](LICENSE)
