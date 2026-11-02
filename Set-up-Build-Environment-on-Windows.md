**Note:** This is only a one-time setup guide. For actually building KeePassXC, please refer to our [build guide](Building-KeePassXC).

## Setup Visual Studio Environment
We recommend building KeePassXC using Visual Studio to maximize feature availability. Visual Studio is free to use and dependencies are provided from trusted sources or self-built using Vcpkg.

### Install Visual Studio
1. Download and install Visual Studio Community 2022: https://visualstudio.microsoft.com/downloads/

2. At a minimum, ensure the following options are selected. We require at least Windows SDK version 10.0.22000.0. You can also import this installation configuration to auto-select these options: [keepassxc_vsconfig.zip](https://github.com/user-attachments/files/16659860/keepassxc_vsconfig.zip) We recommend you install vcpkg as a component as well. Otherwise you'll have to download and install it manually from https://vcpkg.io/en/getting-started.html.

<img width="960" height="764" alt="Visual Studio Minimal Components" src="https://github.com/user-attachments/assets/7ead83ad-90db-4da5-b3a7-1d03d189ed16" />

3. (Optional) Instead of the entire IDE, you may install [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022) and use [VSCode](https://code.visualstudio.com/download) as an IDE.

### Install Qt6
Qt6 can be built via vcpkg, but that may take hours. For development environments, we recommend you download pre-built Qt binaries from [qt.io](https://www.qt.io/development/download-qt-installer-oss).

### Install Asciidoctor
1. Download and install Ruby without devkit: https://rubyinstaller.org/downloads/

    a. Make sure to **uncheck** install MSYS2/MINGW on the final install screen.

2. Open a command prompt and run: `gem install asciidoctor`

3. In the same command prompt, test the install by running: `asciidoctor`

### Packaging Requirements
To build an installation package when running ```make package``` you need to have the WiX toolset installed. You can obtain it from https://github.com/wixtoolset/wix3/releases

Once installed you will need to add the toolset folder to your MSYS PATH environment: ```export PATH="${PATH}:/c/Program Files (x86)/WiX Toolset v3.11/bin"```
