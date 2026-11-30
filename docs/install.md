# Installation

This file documents the installation process of Proteus.  
Use the following steps to build proteus from source.

## Prerequisites

- For debian based OSes

```
sudo apt install -y build-essential pkg-config libssl-dev
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

- For arch based OSes

```
sudo pacman -S base-devel pkgconf openssl rustup
```

---

## Quick Install

Installs to `/home/user/.cargo/bin/proteus`

```
cargo install --git https://github.com/unblockable/proteus.git
/home/user/.cargo/bin/proteus --help
```

## Full Procedure

1. Clone the repo and enter the repo directory

```
git clone https://github.com/unblockable/proteus.git
cd proteus
```

2. Install the rust toolchain used by proteus

```
rustup toolchain install
```

3. Build and verify proteus in release mode

```
cargo build --release
./target/release/proteus --help
```

or build and verify in debug mode

```
cargo build
./target/debug/proteus --help
```

This completes the installation process of Proteus.

---
