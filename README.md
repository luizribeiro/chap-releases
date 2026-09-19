# chap releases

Prebuilt binaries of CHAP (Consent-Honoring Agent Platform), a coding agent that only does what you have consented to. Its tools run inside a sandboxed virtual machine, and its capabilities come from WebAssembly plugins.

This repository only hosts releases; the source is not public.

## Install

### macOS (Apple Silicon)

```sh
brew install luizribeiro/chap/chap
```

### Linux (x86_64 and ARM64)

Requires `/dev/kvm` and the `libcap-ng` library:

```sh
curl -fsSL https://github.com/luizribeiro/chap-releases/releases/latest/download/install.sh | sh
```

The installer honours `CHAP_VERSION`, `CHAP_INSTALL_DIR` (default `~/.local/share/chap`) and `CHAP_BIN_DIR` (default `~/.local/bin`).

## First run

Create `~/.config/chap/chap.json`. The Linux installer renders one from `share/chap/chap.json.in`; Homebrew prints the equivalent steps in its caveats. Set `base_url`, `model`, and `api_key_env` for your OpenAI-compatible provider, then export the named API key:

```sh
export OPENAI_API_KEY="..."
```

CHAP refuses to load a plugin until you approve its grants:

```sh
chap grants review <plugin>
chap grants approve <plugin>
```

Run `chap` from the project directory. That directory is mounted read-write at `/mnt/workspace` inside the sandbox.

## Verify a download

Every tarball ships with a `.sha256` file:

```sh
shasum -a 256 -c chap-X.Y.Z-<target>.tar.gz.sha256
```

## Uninstall

Homebrew: `brew uninstall chap`. Installer: remove `~/.local/share/chap` and `~/.local/bin/chap`. Configuration lives in `~/.config/chap` and state in `~/.local/state/chap`.

## Status

CHAP is early software, so expect rough edges. No license has been chosen yet; all rights are reserved for now.
