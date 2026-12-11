<div align="center">

<img src="assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker ASCII octopus logo">

# ghacker

**One terminal for your GitHub accounts.**

A CLI for developers who use more than one GitHub identity. Save account aliases, inspect repository status, and choose an account for repository operations.

[![CI](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6)](https://pypi.org/project/github-hacker/) [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#install) [![MIT](https://img.shields.io/badge/License-MIT-38bdf8)](LICENSE) [![README views](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[Install](#install) · [Quick start](#quick-start) · [Commands](#commands) · [Report an issue](https://github.com/SSBun/GithubHacker/issues)

[English](README.md) · [简体中文](docs/i18n/zh-CN/README.md) · [繁體中文](docs/i18n/zh-TW/README.md) · [日本語](docs/i18n/ja/README.md) · [한국어](docs/i18n/ko/README.md) · [Deutsch](docs/i18n/de/README.md) · [Français](docs/i18n/fr/README.md) · [Español](docs/i18n/es/README.md) · [Português (Brasil)](docs/i18n/pt-BR/README.md) · [Русский](docs/i18n/ru/README.md)

</div>

<p align="center">
  <img src="assets/images/account-demo.svg" width="880" alt="Local account demo">
</p>

<a id="install"></a>

## Install

Current source requires Git and Python 3.10 or later. Install in a virtual environment; this does not edit your shell startup files.

### Source installation

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

On Windows PowerShell, create the environment with `python -m venv .venv` and activate it with `.venv\Scripts\Activate.ps1`.

### Published package

```bash
python -m pip install github-hacker==0.3.0
github-hacker --help
```

The package name remains `github-hacker`. The published PyPI 0.3.0 package has the `github-hacker` command; current source has `ghacker`. The older Homebrew formula and install scripts target the old command. Do not use their installation instructions for the current source.
<a id="quick-start"></a>

## Quick start

Create your own GitHub personal access token with only the permissions needed for your operation and repository. Login verifies the token before storing it. The alias is a local name, not a new GitHub account.

[GitHub personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

```bash
ghacker login personal YOUR_GITHUB_TOKEN
ghacker config list
ghacker status owner/repo
ghacker star owner/repo --account personal
```

`config list` reads local aliases without contacting GitHub. `status` queries all stored accounts. Star, Unstar, Watch and Unwatch change GitHub state; omit `--account` only when you intend to use every stored account.
<a id="demo"></a>

## Local account demo

This is real CLI output captured with isolated sample account data. It shows two aliases, removes one local alias, then lists the remaining alias. It makes no GitHub API calls, uses no real credentials, and does not revoke a token. An accessible text transcript is also available.

[Transcript](assets/images/account-demo.txt) · [ghacker --help](assets/images/terminal-help.svg)

<a id="commands"></a>

## Commands

Input accepts `owner/repo` or a GitHub repository URL. `-a` is short for `--account`. Use `ghacker <command> --help` for options.

| Command | Behavior |
| --- | --- |
| `ghacker / ghacker --help` | Top-level help and ASCII octopus; supports `NO_COLOR=1` |
| `ghacker --version` | Installed version |
| `ghacker login <name> <token>` | Verify and add or replace a local alias |
| `ghacker logout <name>` | Remove local alias; token remains active |
| `ghacker config list` | List local aliases; no API request |
| `ghacker config whoami` | Query every saved account |
| `ghacker config validate` | Validate authentication for every saved token |
| `ghacker config import <file>` | Import JSON; existing aliases skipped unless `--force` |
| `ghacker config export <file>` | Export all records and tokens; overwrites destination |
| `ghacker star <repo> [-a <name>]` | Star; defaults to all accounts |
| `ghacker unstar <repo> [-a <name>]` | Unstar; defaults to all accounts |
| `ghacker watch <repo> [-a <name>]` | Subscribe to notifications; defaults to all accounts |
| `ghacker unwatch <repo> [-a <name>]` | Unsubscribe; defaults to all accounts |
| `ghacker status <repo>` | Query Star and Watch status for all accounts |
| `ghacker fork <repo>` | Fork for all accounts; single-account option is broken |
| `ghacker info <repo> [-a <name>]` | Repository summary; defaults to first saved account |

```bash
ghacker config import --help
ghacker star --help
```

<a id="configuration"></a>

## Configuration and tokens

Accounts are stored in `~/.githubhacker/accounts.json` with plaintext tokens. There is no keychain integration, encryption, or explicit restrictive file mode. Export includes all tokens and overwrites an existing destination; import validates tokens, skips existing aliases, and overwrites them only with `--force`.

Tokens supplied as command arguments can appear in shell history and process lists. Do not commit configuration or exports. `logout` removes only the local record; revoke tokens in GitHub settings. The JSON below uses placeholders, not working credentials.

```json
{
  "personal": {
    "token": "YOUR_GITHUB_TOKEN",
    "username": "YOUR_GITHUB_USERNAME"
  }
}
```

```bash
ghacker config export accounts.json
ghacker config import accounts.json
```

<a id="limits"></a>

## Limits and release status

- Batch operations run sequentially and are not atomic. Inspect per-account results; an exit code alone does not establish that every operation succeeded.
- `fork --account` has a known argument mismatch and is not usable. Use `fork` without that option only if you intend to fork with every stored account.
- Authentication checks do not prove sufficient repository permissions. Private repositories, organization policies and API rate limits can still block an operation. Current source requires Python 3.10+, while PyPI 0.3.0 metadata still declares 3.9+.
- CLI messages remain in English. README translations do not imply a localized app. Published package and CI badges report their own remote state, not a new release or full functional verification of this checkout.

<a id="documentation"></a>

## Documentation

- [Current source documentation](README.md)
- [Brand assets](assets/images/README.md)
- [Project website](https://ssbun.github.io/GithubHacker/)
- [Report an issue](https://github.com/SSBun/GithubHacker/issues)
- [CI](.github/workflows/ci.yml)

Troubleshoot: check the installed command and version first; use `config validate` for authentication and inspect the operation result for permission or rate-limit failures. Never attach tokens to an issue.

README views counts image requests, not unique people; caching and repeat requests affect it.
<a id="development"></a>

## Development and verification

Install from source as above. When reporting an issue, include Python version, command, sanitized output and reproduction steps. Do not include tokens, email addresses or private paths.

```bash
python -m pip install -e .
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

Checks for this documentation update used macOS and Python 3.14, local CLI help, isolated sample account management, link and asset validation, and rendered previews. No unit suite or remote Star, Watch or Fork was run. Other platforms are not claimed as verified. CI currently installs the package and runs help, not a full functional suite.
<a id="license"></a>

## License and brand

[MIT](LICENSE)

The existing MIT declaration is provided as a complete LICENSE file. Repository-authored octopus artwork and documentation use the same license; third-party fonts, icons and services retain their own terms. No endorsement or exclusive trademark right is implied.
