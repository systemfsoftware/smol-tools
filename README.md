# pkg-layers

[![CI](https://github.com/systemfsoftware/pkg-layers/actions/workflows/check.yml/badge.svg)](https://github.com/systemfsoftware/pkg-layers/actions/workflows/check.yml)
[![Sandbox conformance](https://github.com/systemfsoftware/pkg-layers/actions/workflows/sandbox.yml/badge.svg)](https://github.com/systemfsoftware/pkg-layers/actions/workflows/sandbox.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

`pkg-layers` is a policy checker for a pnpm workspace. You describe your
architecture as a small config, `pkg-layers.json`: a set of named layers, which
packages belong to each, and which layer-to-layer dependencies are forbidden.
`pkg-layers check` then reads every workspace manifest and refuses the build when
a package reaches across a boundary you meant to keep.

It answers one question mechanically: *did a dependency edge cross a layer it
should not have?* It runs offline, never mutates a file, and exits with a status
your CI can branch on.

## Why

Layering rules rot the moment they live only in a wiki. Someone adds
`"@acme/ui": "workspace:^"` to the core package, the build stays green, and the
architecture quietly inverts. `pkg-layers` makes the rule executable: the config
names the forbidden edges, `check` walks the manifests, and a violation fails the
job with the exact path that broke the rule.

It distinguishes two kinds of edge:

- **judged**: `dependencies`, `optionalDependencies` and `peerDependencies` are
  what ships, so a forbidden one fails the check.
- **reported**: `devDependencies` may point anywhere. They never fail, but a
  cross-layer dev edge is listed so you can see where test-only coupling lives.

## Install

The tool is not published to npm. It ships as this repository's Nix flake, built
from source and pushed to the org cache. The flake provides `packages.default`
and `packages.pkg-layers`, which run the tool under `bubblewrap` on Linux and
`sandbox-exec` on macOS. `packages.pkg-layers-unwrapped` is the raw launcher for a
host that already provides its own sandbox.

```bash
nix profile install github:systemfsoftware/pkg-layers \
  --option extra-substituters https://nix.systemfsoftware.com \
  --option extra-trusted-public-keys 'nix-cache-1:wXA8I4DayNW9q6enUyQA/P/nT38pGSTLt374t3gsn7M='
pkg-layers --help
```

In a flake of your own, add the input and reuse its package:

```nix
{
  nixConfig = {
    extra-substituters = [ "https://nix.systemfsoftware.com" ];
    extra-trusted-public-keys = [ "nix-cache-1:wXA8I4DayNW9q6enUyQA/P/nT38pGSTLt374t3gsn7M=" ];
  };
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    pkg-layers.url = "github:systemfsoftware/pkg-layers";
  };
  outputs = { nixpkgs, pkg-layers, ... }: {
    devShells.x86_64-linux.default = nixpkgs.legacyPackages.x86_64-linux.mkShell {
      packages = [ pkg-layers.packages.x86_64-linux.default ];
    };
  };
}
```

Supported systems are `x86_64-linux`, `aarch64-linux` and `aarch64-darwin`.

## Quick start

Write `pkg-layers.json` at the workspace root:

```json
{
  "layers": {
    "core": {},
    "harness": {},
    "app": { "allowMissing": true }
  },
  "forbid": [
    { "from": "core", "to": ["harness", "app"], "transitive": true },
    { "from": "harness", "to": ["core"] }
  ],
  "packages": {
    "@acme/core": "core",
    "@acme/harness": "harness",
    "@acme/app": "app"
  }
}
```

Run the check:

```console
$ pkg-layers check
core (1)
  @acme/core
harness (1)
  @acme/harness
app (1)
  @acme/app
devDependencies across layers, reported only (1)
  @acme/core (core) -> @acme/harness (harness)
pkg-layers: 3 mapped packages, 3 present, each present package in exactly one of 3 layers; no forbidden edge
```

Now let `core` depend on `app` at runtime:

```console
$ pkg-layers check
ForbiddenEdge: core @acme/core reaches app @acme/app: @acme/core -[dependencies]-> @acme/app
pkg-layers: 1 findings
$ echo $?
1
```

On GitHub Actions the same finding is emitted as an annotation, which the job
summary renders inline on the pull request:

```console
::error title=pkg-layers-ForbiddenEdge::core @acme/core reaches app @acme/app: @acme/core -[dependencies]-> @acme/app
```

## Commands

```sh
pkg-layers check [--root <dir>]
pkg-layers list  [--root <dir>] [--json]
```

`--root` points at a workspace root; it defaults to the current directory.

- `check` reads `pkg-layers.json` and every workspace manifest. On success it
  prints each layer with its packages, the cross-layer `devDependencies`
  (reported, never failed) and a summary line. On failure it prints one finding
  per line and a count.
- `list` prints `package  layer` per mapped package, or a JSON array of
  `{ "package", "category" }` with `--json`.

```console
$ pkg-layers list
@acme/core     core
@acme/harness  harness
@acme/app      app
```

## Exit status

| Status | `check`                                                                                                       | `list`                                          |
| ------ | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| 0      | the workspace passes every rule                                                                                | the map was printed                             |
| 1      | the workspace is refused: a broken rule, or an unreadable or undecodable `pkg-layers.json`, workspace config or `package.json` | `pkg-layers.json` cannot be read or decoded |
| 2      | bad usage: an unknown subcommand or flag, or a `--root` that is not a directory                                | same                                            |

Running the tool with no subcommand, or with `--help`, prints help and exits 0.

## Configuration

`pkg-layers.json` has three keys, decoded strictly with an Effect Schema; an
unexpected key anywhere is a `MapRefused`.

### `layers`

A record of layer name to an optional `{ "allowMissing": true }`. The set of keys
is the set of layers.

A package mapped to a layer with `allowMissing: true` may have no manifest in the
workspace; it is still a known layer, so an edge *into* it is still judged. Layer
names are yours to choose; the tool has none built in.

### `forbid`

A list of rules. Each rule has:

| Field        | Meaning                                                                                                         |
| ------------ | --------------------------------------------------------------------------------------------------------------- |
| `from`       | the layer whose packages are checked                                                                             |
| `to`         | a list of target layer names, or `"*"` for every other layer                                                     |
| `transitive` | when `true`, judge the from-package's whole runtime closure through same-layer packages; when absent, judge direct edges only |

With `"transitive": true`, a `core` package that depends on another `core`
package that depends on `harness` is refused, and the finding prints the whole
path.

### `packages`

A record of package name to layer name. A mapped package whose layer is not in
`layers` is a `MapRefused`.

### Workspace discovery

`pkg-layers` does not hard-code `packages/**`. It discovers workspace members
from the root, in this order:

1. `pnpm-workspace.yaml`'s `packages:` globs, including `!` exclusions;
2. otherwise the root `package.json`'s `workspaces` field, as an array or as
   `{ "packages": [...] }`.

A directory matched by a glob is a member only when it holds a `package.json`.
With neither file present, the check is refused with `WorkspacesRefused`.

## Findings

| Finding             | When                                                                                                              |
| ------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `MapRefused`        | `pkg-layers.json` is missing, is not JSON, does not decode, or references a layer that `layers` does not declare  |
| `WorkspacesRefused` | neither `pnpm-workspace.yaml` nor a root `package.json` declares workspace packages                               |
| `ManifestRefused`   | a member's `package.json` cannot be read or decoded                                                                |
| `DuplicateManifest` | two manifests declare the same package name                                                                         |
| `MissingPackage`    | a mapped package's layer is not `allowMissing`, and no workspace manifest declares it                              |
| `UnmappedPackage`   | a workspace manifest's name is not in `packages`                                                                   |
| `ForbiddenEdge`     | a judged edge (`dependencies`, `optionalDependencies`, `peerDependencies`) crosses a forbidden pair, directly or transitively |

`devDependencies` never produce a `ForbiddenEdge`.

## Sandbox

The shipped `pkg-layers` is a launcher that runs the tool inside a sandbox, so a
bug in the checker cannot read your home directory, reach the network, or write
outside `/tmp`. On Linux it uses `bubblewrap`:

```text
--ro-bind /nix/store /nix/store   --dev /dev   --proc /proc   --tmpfs /tmp
--unshare-all   --new-session   --clearenv   --die-with-parent
--ro-bind <root> <root>   --chdir <root>
```

`<root>` is the `--root` value (made absolute), or the current directory when
absent. It must be a plain path in `[A-Za-z0-9_/.-]` and not `/`, `$HOME` or
empty; a refused root is an error, because the tool must read its config and
manifests from that tree. A fresh `/proc` is mounted because the Bun runtime
reads it; the host `/etc`, `/usr` and `/proc` stay unreadable, and the host
environment is cleared.

On macOS the same function emits a `sandbox-exec` profile with `(deny default)`,
network denied and read-only access to the root.

The conformance workflow runs the same probe raw and sandboxed and asserts no
network, no host environment, no host `$HOME`, and no writes outside `/tmp`.

### Inside another sandbox

Some outer sandboxes forbid nested namespaces, and there `bwrap` dies with `Failed to make / slave`. The wrapper stands down only when two things hold: the outer sandbox sets `SANDBOX_DELEGATED=1`, and creating a namespace fails. It then runs the tool on the checked directory with a scrubbed environment. The wrapper's own confinement is gone at that point, and the outer sandbox is the only boundary. The decision comes from [tool-sandbox](https://github.com/systemfsoftware/tool-sandbox)'s `delegationGate`. With the signal set where nesting works, it exits 126. On Linux, `checks.<system>.sandbox-stands-down` proves all three cases under a filter that denies the namespace calls.

### Ubuntu 24.04 and later

An unprivileged `bubblewrap` needs unprivileged user namespaces. Ubuntu 24.04 and
later set `kernel.apparmor_restrict_unprivileged_userns=1`, which makes the
launcher fail at loopback setup (`bwrap: loopback: Failed RTM_NEWADDR: Operation
not permitted`). Either set that sysctl to `0` in the job, or run
`packages.pkg-layers-unwrapped` on a runner that is already the outer boundary:

```yaml
- name: Permit unprivileged user namespaces for bubblewrap
  run: |
    if [ -e /proc/sys/kernel/apparmor_restrict_unprivileged_userns ]; then
      sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
    fi
```

The sandboxed tool accepts a `--root` outside the current directory: the launcher
binds exactly that directory read-only and rewrites the argument to its absolute
path.

## Run in CI

`check` sets its process exit status, so any CI can gate on it. On GitHub Actions
the findings become annotations automatically, because the tool detects
`GITHUB_ACTIONS=true`:

```yaml
- run: pkg-layers check
```

## Contributing

Development setup, the check chain and the release process are in
[CONTRIBUTING.md](CONTRIBUTING.md).

## Support

Issues and questions go to
[GitHub Issues](https://github.com/systemfsoftware/pkg-layers/issues).

## License

[Apache-2.0](LICENSE)
