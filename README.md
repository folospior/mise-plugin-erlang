# mise-plugin-erlang

A [mise](https://mise.jdx.dev/) plugin that installs pre-built glibc Erlang/OTP binaries from [gleam-community/erlang-linux-builds](https://github.com/gleam-community/erlang-linux-builds).

## Requirements

- Linux (x86_64 or aarch64)
- `curl`
- `tar`

## Installation

```sh
mise plugin install erlang https://github.com/folospior/mise-plugin-erlang
```

## Usage

```sh
# List all available versions
mise ls-remote erlang

# Install a specific version
mise install erlang@28.4

# Set the global version
mise use -g erlang@28.4
```

## Variants

This plugin installs the **glibc** variant of Erlang/OTP, which is compatible with most popular Linux distributions (Debian, Ubuntu, Arch Linux, Fedora, RHEL, OpenSUSE, etc.).

The builds are provided by [gleam-community/erlang-linux-builds](https://github.com/gleam-community/erlang-linux-builds) and include:

- Erlang/OTP with ncurses, OpenSSL, and zlib statically linked (works out-of-the-box)
- A pre-built [rebar3](https://github.com/erlang/rebar3)

**Note:** `wx`, `debugger`, `observer`, `jinterface`, and `odbc` are not included. See the [upstream README](https://github.com/gleam-community/erlang-linux-builds#readme) for details.

## GitHub API Rate Limits

If you encounter GitHub API rate limit errors when listing versions, set a GitHub token:

```sh
export GITHUB_TOKEN=your_token_here
# or
export GITHUB_API_TOKEN=your_token_here
```