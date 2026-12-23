# Cate Cash

Cate Cash is a planned hard fork of Zcash. Its only planned economic change is
to remove all protocol-mandated development funding from the block subsidy;
otherwise, Cate Cash will mirror Zcash. This repository is based on Zebra,
the Zcash full node implementation.

At the fork height, Cate Cash will end both current development allocations:
the 12% deferred pool contribution and the 8% Future Dev and Legal Defense
Fund contribution. The full block subsidy will instead be available to
miners, without changing total issuance. The chains will share their history
through the block before the fork, preserving existing balances.

Cate Cash will use its own consensus branch ID, DNS seed nodes, peer network
magic, ports, and fork checkpoints to operate as a separate network. Zcash
address formats, prefixes, and key derivation will stay the same. Wallets and
explorers should clearly identify which chain they are showing.

The current development branch implements the subsidy and transaction branch
rules, a separate peer magic and port, and a separate state namespace. The
proposed Mainnet activation is block 3,900,000. This height is provisional
until a release and chain launch are announced. Cate Cash DNS seeds, a
validated pre-fork state import, independent nodes, and a funded-wallet
rehearsal are still required before launch. The private rehearsal activation
must be set after the rehearsal wallet's Zcash deposit confirms.

Do not point this node at a Zcash peer or use its isolated state directory as
a substitute for Zcash's. It retains Zcash address formats so an existing
private key can recognize its shared pre-fork funds, but transactions after
the fork belong to separate chains.

We are retiring the earlier Cate Cash soft fork because it attracted too
little interest, and some of its proposed changes need more testing.

## Upstream Zebra documentation

The documentation below comes from upstream Zebra and describes the Zcash
node. Cate Cash-specific instructions will be added as they are ready.

![Zebra logotype](https://zfnd.org/wp-content/uploads/2022/03/zebra-logotype.png)

---

[![Tests](https://github.com/ZcashFoundation/zebra/actions/workflows/tests-unit.yml/badge.svg)](https://github.com/ZcashFoundation/zebra/actions/workflows/tests-unit.yml)
[![Lint](https://github.com/ZcashFoundation/zebra/actions/workflows/lint.yml/badge.svg)](https://github.com/ZcashFoundation/zebra/actions/workflows/lint.yml)
[![End-to-End Tests](https://github.com/ZcashFoundation/zebra/actions/workflows/tests-e2e.yml/badge.svg)](https://github.com/ZcashFoundation/zebra/actions/workflows/tests-e2e.yml)
[![codecov](https://codecov.io/gh/ZcashFoundation/zebra/branch/main/graph/badge.svg)](https://codecov.io/gh/ZcashFoundation/zebra)
[![Build docs](https://github.com/ZcashFoundation/zebra/actions/workflows/book.yml/badge.svg)](https://github.com/ZcashFoundation/zebra/actions/workflows/book.yml)
[![Deploy Nodes (GCP)](https://github.com/ZcashFoundation/zebra/actions/workflows/zfnd-deploy-nodes-gcp.yml/badge.svg)](https://github.com/ZcashFoundation/zebra/actions/workflows/zfnd-deploy-nodes-gcp.yml)
![License](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)

- [Getting Started](#getting-started)
  - [Docker](#docker)
  - [Manual Install](#manual-install)
- [CI/CD Architecture](#cicd-architecture)
- [Documentation](#documentation)
- [User support](#user-support)
- [Security](#security)
- [License](#license)

[Zebra](https://zebra.zfnd.org/) is a Zcash full node written in Rust.

## Getting Started

You can run Zebra using our [Docker
image](https://hub.docker.com/r/zfnd/zebra/tags) or you can install it manually.

### Docker

This command will run our latest release, and sync it to the tip:

```sh
docker run -d \
  --name zebra \
  -p 8233:8233 \
  -v zebrad-cache:/home/zebra/.cache/zebra \
  zfnd/zebra:latest
```

The `-p 8233:8233` flag exposes the P2P port so other Zcash nodes can connect to
yours, and `-v` persists the chain state across restarts (use port `18233` for
Testnet). For more information, read our [Docker
documentation](https://zebra.zfnd.org/user/docker.html).

### Manual Install

Building Zebra requires [Rust](https://www.rust-lang.org/tools/install),
[libclang](https://clang.llvm.org/doxygen/group__CINDEX.html), and a C++
compiler. Below are quick summaries for installing these dependencies.

[//]: # "The empty lines in the `summary` tag below are required for correct Markdown rendering."

<details><summary>

#### General Instructions for Installing Dependencies

</summary>

1. Install [`cargo` and `rustc`](https://www.rust-lang.org/tools/install).
2. Install Zebra's build dependencies:
   - **libclang**, which is a library that comes under various names, typically
     `libclang`, `libclang-dev`, `llvm`, or `llvm-dev`;
   - **clang** or another C++ compiler (`g++,` which is for all platforms or
     `Xcode`, which is for macOS);
   - **[`protoc`](https://grpc.io/docs/protoc-installation/)** (optional).

</details>

[//]: # "The empty lines in the `summary` tag below are required for correct Markdown rendering."

<details><summary>

#### Dependencies on Arch Linux

</summary>

```sh
sudo pacman -S rust clang protobuf
```

Note that the package `clang` includes `libclang` as well. If you hit a
compiling failure in `rocksdb`, see the [GCC 15 workaround](#gcc-15-workaround)
below.

</details>

<details><summary>

#### GCC 15 workaround

</summary>

GCC 15, which is the default on many recent distros like Arch Linux and Ubuntu
25 onwards, introduces a compiling failure in the version of the `rocksdb`
dependency used by Zebra. A workaround is running the following before
installing Zebra:

```sh
export CXXFLAGS="$CXXFLAGS -include cstdint"
```

</details>

On `x86_64` or `aarch64` Linux (glibc 2.34+), you can skip the build dependencies
and use a pre-built binary. Most
[GitHub releases](https://github.com/ZcashFoundation/zebra/releases) from v6.0.0
on attach `zebrad` archives, a checksum file signed with Cosign, and a Sigstore
build-provenance attestation for each archive. To check the signature and the
attestation before you run `zebrad`, download and verify the archive as
described in [Pre-built
binaries](https://zebra.zfnd.org/user/install.html#pre-built-binaries).

You can also install a release binary with
[`cargo binstall`](https://github.com/cargo-bins/cargo-binstall). It downloads the
binary from the GitHub release, but it does not check the signature or the
attestation:

```sh
cargo binstall zebrad
```

Otherwise, once you have the dependencies in place, you can build and install
Zebra from source with:

```sh
cargo install --locked zebrad
```

Alternatively, you can install it from GitHub:

```sh
cargo install --git https://github.com/ZcashFoundation/zebra --tag v6.0.0 zebrad
```

You can start Zebra by running

```sh
zebrad start
```

Refer to the [Building and Installing
Zebra](https://zebra.zfnd.org/user/install.html) and [Running
Zebra](https://zebra.zfnd.org/user/run.html) sections in the book for enabling
optional features, detailed configuration and further details.

## CI/CD Architecture

Zebra uses a comprehensive CI/CD system built on GitHub Actions to ensure code
quality, maintain stability, and automate routine tasks. Our CI/CD
infrastructure:

- Runs automated tests on every PR and commit.
- Manages deployments to various environments.
- Handles cross-platform compatibility checks.
- Automates release processes.

For a detailed understanding of our CI/CD system, including workflow diagrams,
infrastructure details, and best practices, see our [CI/CD Architecture
Documentation](.github/workflows/README.md).

## Documentation

The Zcash Foundation maintains the following resources documenting Zebra:

- The Zebra Book:
  - [General Introduction](https://zebra.zfnd.org/index.html),
  - [User Documentation](https://zebra.zfnd.org/user.html),
  - [Developer Documentation](https://zebra.zfnd.org/dev.html).

  - User guides of note:
    - [Zebra Health Endpoints](https://zebra.zfnd.org/user/health.html) — liveness/readiness checks for Kubernetes and load balancers

- The [documentation of the public
  APIs](https://docs.rs/zebrad/latest/zebrad/#zebra-crates) for the latest
  releases of the individual Zebra crates.

- The [documentation of the internal APIs](https://zebra.zfnd.org/internal)
  for the `main` branch of the whole Zebra monorepo.

## User support

If Zebra doesn't behave the way you expected, [open an
issue](https://github.com/ZcashFoundation/zebra/issues/new/choose). We regularly
triage new issues and we will respond. We maintain a list of known issues in the
[Troubleshooting](https://zebra.zfnd.org/user/troubleshooting.html) section of
the book.

If you want to chat with us, [Join the Zcash Foundation Discord
Server](https://discord.com/invite/aRgNRVwsM8) and find the "zebra-support"
channel.

## Security

Zebra has a [responsible disclosure
policy](https://github.com/ZcashFoundation/zebra/blob/main/SECURITY.md), which
we encourage security researchers to follow.

## License

Zebra is distributed under the terms of both the MIT license and the Apache
License (Version 2.0). Some Zebra crates are distributed under the [MIT license
only](LICENSE-MIT), because some of their code was originally from MIT-licensed
projects. See each crate's directory for details.

See [LICENSE-APACHE](LICENSE-APACHE) and [LICENSE-MIT](LICENSE-MIT).
