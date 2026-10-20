
<img width="468" height="60" alt="banner" src="https://github.com/user-attachments/assets/7b3f6021-f623-4272-b647-c1bf6857ba04" />

# Introduction

MusStream is an open-source decentralized music streaming app that allows you to customize your library (also known as feed). This app takes data called [Sources](https://github.com/FranciumSoftware/MusStream/wiki/Sources) to expend your library. On top of that, the app provide you basic music app features such as playlists and viewing lyrics.

# Installation

## Windows

On Windows operating systems you can download the `.msi` installer for the [release page](https://github.com/FranciumSoftware/MusStream/releases). Once you downloaded it, you just have to open the file and follow the instructions on the screen.

## Linux

If available, you can download the deb package from the  [release page](https://github.com/FranciumSoftware/MusStream/releases) and install it with the command `apt install ./MusStream-X.X.X.deb`.

## MacOS

If available, you can download the deb package from the  [release page](https://github.com/FranciumSoftware/MusStream/releases) and install it by double-clicking on the `.dmg` file and dragging the app in the Applications folder.

## Build from source

Before starting, we assume that you have completed the [Prerequises](https://github.com/FranciumSoftware/MusStream/wiki/Prerequises)] section. To do this, here are the following states:
1. Clone the repo
   ```bash
   git clone https://github.com/FranciumSoftware/MusStream.git | cd MusStream
   ```
2. Build MusStream
   ```bash
   cargo run
   ```