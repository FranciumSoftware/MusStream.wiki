To build MusStream from source or contributing, you need to have some tools already installed.
# Linux

## 1. Install the rust toolchain
You can install the rust toolchain by running this command:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
```
## 2. Install dependencies
To build MusStream, you need to have some libraries installed.
### Debian / Ubuntu
```bash
sudo apt update
sudo apt install -y pkg-config libfontconfig1-dev libasound2-dev
```
### Fedora/RedHat
```bash
sudo dnf install alsa-lib-devel pkg-config fontconfig
```
### Arch based distros
```bash
sudo pacman install alsa-lib pkgconf fontconfig
```

# Windows

For Windows you just need to install the rust toolchain by downloading it on [rust's official website](https://rust-lang.org/tools/install/) and installing it.

# MacOS
Install it by running:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

# Next topic
You are now ready to go on the [Installation section](https://github.com/FranciumSoftware/MusStream/wiki/MusStream#Installation).