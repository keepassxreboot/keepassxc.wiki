**Note:** This is only a one-time setup guide. For actually building KeePassXC, please refer to our [build guide](Building-KeePassXC).

### Install the build toolchain
You can skip this step if you have a working C++ toolchain (g++, cmake and make)

On **Debian/Ubuntu**:

```bash
sudo apt install build-essential cmake g++ asciidoctor
```

On **Fedora/RHEL/CentOS**:

```bash
sudo dnf install make automake gcc-c++ cmake rubygem-asciidoctor 
```

On **Arch Linux**:

```bash
sudo pacman -S cmake make gcc asciidoctor
```
or
```bash
sudo pacman -S cmake make gcc-multilib asciidoctor
```

### Install the required dependencies

On **Debian/Ubuntu**:

```bash
sudo apt install qt6-base-dev qt6-svg-dev qt6-tools-dev libusb-1.0-0-dev \
    libbotan-3-dev zlib1g-dev libminizip-dev libpcsclite-dev libkeyutils-dev \
    libxi-dev libxtst-dev libqrencode-dev
```

On **Fedora/RHEL/CentOS**:

```bash
sudo dnf install qt5-qtbase-devel qt5-qtbase-private-devel qt5-linguist qt5-qttools \
    qt5-qtsvg-devel libargon2-devel qrencode-devel botan3-devel readline-devel \
    keyutils-libs-devel zlib-devel pcsc-lite-devel libusb1-devel libXi-devel \
    libXtst-devel qt5-qtx11extras-devel minizip-compat-devel
```

**CentOS** requires more up-to-date packages, provided here: https://copr.fedorainfracloud.org/coprs/bugzy/keepassxc/

On **Arch Linux**:
```bash
sudo pacman -S qt5-base qt5-tools qt5-svg argon2 botan qrencode zlib readline \
    keyutils pcsclite libusb libxi libxtst qt5-x11extras minizip
```

### Update your environment regularly

On **Debian/Ubuntu**:

```bash
sudo apt-get update && sudo apt-get upgrade
```

On **Fedora/RHEL/CentOS**:

```bash
sudo dnf update && sudo dnf upgrade
```

On **Arch Linux**:

```bash
sudo pacman -Syyuu
```