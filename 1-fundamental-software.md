# Setup guide for a development machine on macOS

This file contains the **Fundamental Software** section of my [Setup guide for a development machine on macOS](https://github.com/EnduranceCode/mac-setup-guide). The introduction to this guide as well as its full *Table of Contents* can be found on the [README.md](./README.md) file of this repository. The *Table of Contents* of this section is shown below.

## Table of Contents

1. [Fundamental Software](#1-fundamental-software)
    1. [Browser](#11-browser)
    2. [Terminal](#12-terminal)
    3. [Xcode Command Line Tools](#13-xcode-command-line-tools)
    4. [Package Manager](#14-package-manager)
    5. [Git](#15-git)
    6. [KeePassXC](#16-keepassxc)

## 1. Fundamental Software

### 1.1. Browser

With [Lubuntu](https://lubuntu.me) I use [Firefox](https://www.mozilla.org/firefox/new/) as my default browser. On macOS I want to stay close to that setup, so [Firefox](https://www.mozilla.org/firefox/new/) remains my first choice, although [Google Chrome](https://www.google.com/chrome/) may still be useful for a few work-specific tasks.

#### 1.1.1. Firefox

[**Firefox**](https://www.mozilla.org/firefox/new/) is a cross-platform web browser developed by [Mozilla](https://en.wikipedia.org/wiki/Mozilla).

##### 1.1.1.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**Firefox**](https://www.mozilla.org/firefox/new/) with [Homebrew](https://brew.sh/), execute the following command on the macOS Terminal:

```bash
brew install --cask firefox
```

##### 1.1.1.2. Configuration

Set [**Firefox**](https://www.mozilla.org/firefox/new/) preferences as desired and then install the following extensions:

+ [AWS Extend Switch Roles](https://addons.mozilla.org/firefox/addon/aws-extend-switch-roles3/)
+ [ColorZilla](https://addons.mozilla.org/firefox/addon/colorzilla/)
+ [Firefox Facebook Container](https://addons.mozilla.org/en-US/firefox/addon/facebook-container/)
+ [Firefox Multi-Account Containers](https://addons.mozilla.org/firefox/addon/multi-account-containers/)
+ [FoxyProxy Standard](https://addons.mozilla.org/en-US/firefox/addon/foxyproxy-standard/)
+ [KeePassXC-Browser](https://addons.mozilla.org/firefox/addon/keepassxc-browser/)
+ [Linkding](https://addons.mozilla.org/en-US/firefox/addon/linkding-extension/)
+ [Markdown Viewer](https://addons.mozilla.org/en-US/firefox/addon/markdown-viewer-chrome/)
+ [Raindrop.io](https://addons.mozilla.org/firefox/addon/raindropio/)
+ [Search by Image](https://addons.mozilla.org/en-US/firefox/addon/search_by_image/)
+ [Tab Session Manager](https://addons.mozilla.org/firefox/addon/tab-session-manager/)
+ [Wapplyzer](https://addons.mozilla.org/firefox/addon/wappalyzer/)

Set the desired options for all the above extensions. The folder `root/home/user/browser/extensions` in the [**system-configuration-files**](https://github.com/EnduranceCode/system-configuration-files) repository contains settings that can be imported to the browser extensions that support it.

#### 1.1.2. Google Chrome

[**Google Chrome**](https://www.google.com/chrome/) is a cross-platform web browser developed by [Google](https://en.wikipedia.org/wiki/Google).

##### 1.1.2.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**Google Chrome**](https://www.google.com/chrome/) with [Homebrew](https://brew.sh/), execute the following command on the macOS Terminal:

```bash
brew install --cask google-chrome
```

##### 1.1.2.2. Configuration

Set [**Google Chrome**](https://www.google.com/chrome/) preferences as desired and then install the following extensions:

+ [AWS Extend Switch Roles](https://chrome.google.com/webstore/detail/aws-extend-switch-roles/jpmkfafbacpgapdghgdpembnojdlgkdl)
+ [ColorZilla](https://chromewebstore.google.com/detail/colorzilla/bhlhnicpbhignbdhedgjhgdocnmhomnp)
+ [JSON Formatter](https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa)
+ [KeePassXC-Browser](https://chrome.google.com/webstore/detail/keepassxc-browser/oboonakemofpalcgghocfoadofidjkkk)
+ [Linkding](https://chromewebstore.google.com/detail/linkding-extension/beakmhbijpdhipnjhnclmhgjlddhidpe)
+ [Proxy SwitchyOmega](https://chrome.google.com/webstore/detail/proxy-switchyomega/padekgcemlokbadohgkifijomclgjgif)
+ [Raindrop.io](https://chromewebstore.google.com/detail/raindropio/ldgfbffkinooeloadekpmfoklnobpien)
+ [Tab Session Manager](https://chrome.google.com/webstore/detail/tab-session-manager/iaiomicjabeggjcfkbimgmglanimpnae)
+ [Wapplyzer](https://chromewebstore.google.com/detail/wappalyzer-technology-pro/gppongmhjkpfnbhagpmjfkannfbllamg)

Set the desired options for all the above extensions. The folder `root/home/user/browser/extensions` in the [**system-configuration-files**](https://github.com/EnduranceCode/system-configuration-files) repository contains settings that can be imported to the browser extensions that support it.

### 1.2. Terminal

The default [**Terminal**](https://support.apple.com/guide/terminal/welcome/mac) application on macOS is good enough for a first Mac setup and for a large amount of daily development work. Because this will be my first Mac laptop, I prefer to start with the default terminal instead of immediately replacing it with another emulator.

For this first iteration of the guide, the default Terminal is the recommended choice.

#### 1.2.1. Configuration

Open the **Terminal** application from `Applications -> Utilities -> Terminal` and then review the profile settings as desired.

The minimum configuration I want is:

+ A readable monospace font
+ Sufficient scrollback history
+ A window size that is comfortable for split-screen work

[iTerm2](https://iterm2.com/) is a valid alternative, but there is no strong reason to add it to this guide yet.

### 1.3. Xcode Command Line Tools

The [**Xcode Command Line Tools**](https://developer.apple.com/xcode/resources/) are Apple-provided developer tools that include `git`, the `clang` C/C++ compiler toolchain, `make`, headers, and other utilities needed by many installers and build systems. On macOS they are a foundational dependency for development work and for [Homebrew](https://brew.sh/).

They are not the full **Xcode** IDE. For this guide, the command line tools are the important part.

#### 1.3.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install the [**Xcode Command Line Tools**](https://developer.apple.com/xcode/resources/), execute the following command on the macOS Terminal:

```bash
xcode-select --install
```

Accept the graphical prompt and complete the installation.

#### 1.3.2. Verification

Check if the installation was properly made with the following commands:

```bash
xcode-select -p
git --version
clang --version
```

### 1.4. Package Manager

[**Homebrew**](https://brew.sh/) is the package manager of choice for this guide. It is the preferred way to install software on this macOS machine whenever the software is available through Homebrew and there is no strong reason to prefer a direct installer.

#### 1.4.1. Install Homebrew

![macOS](https://img.shields.io/badge/macOS-black)

To install [**Homebrew**](https://brew.sh/), execute the following command on the macOS Terminal:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Homebrew will probably ask for administrator credentials during installation. That is acceptable, because Homebrew installs under `/opt/homebrew` on Apple Silicon Macs and some setup steps require elevation.

After the installation is complete, Homebrew will show shell configuration instructions. For Apple Silicon Macs the upcoming snippet is typically required in `~/.zprofile`:

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Apply the shell changes with the following command:

```bash
source ~/.zprofile
```

#### 1.4.2. Verification and maintenance

To verify if [**Homebrew**](https://brew.sh/) installation was properly made, execute the following commands:

```bash
brew --version
brew doctor
```

To update Homebrew metadata and all installed packages, execute the following commands:

```bash
brew update
brew upgrade
```

### 1.5. Git

[**Git**](https://git-scm.com/) is included with the [**Xcode Command Line Tools**](#13-xcode-command-line-tools), so there is no need for a separate Git installation in this guide.

#### 1.5.1. Verification

Check if the installation is available with the following command:

```bash
git --version
```

#### 1.5.2. Git configuration

To set [Git's global configuration](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup), replace the **{LABELS}** in the following commands as appropriate and then execute them on the macOS Terminal.

```bash
git config --global core.editor nano
git config --global fetch.prune true
git config --global init.defaultBranch master
git config --global pull.rebase true
git config --global user.name "{USER_NAME}"
git config --global user.email {USER_EMAIL}
git config --list
```

> **Label Definition**
>
> + **{USER_NAME}** : The name of the user
> + **{USER_EMAIL}** : The e-mail of the user

Instructions for a more detailed Git global configuration can be found in the [Git Official Documentation](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup).

### 1.6. KeePassXC

[**KeePassXC**](https://keepassxc.org/) is a cross-platform password manager and remains my preferred choice precisely because it is available on every operating system that I work with.

#### 1.6.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**KeePassXC**](https://keepassxc.org/) with [Homebrew](https://brew.sh/), execute the following command on the macOS Terminal:

```bash
brew install --cask keepassxc
```

#### 1.6.2. Configuration

Set [**KeePassXC**](https://keepassxc.org/) preferences (`KeePassXC -> Settings`) as desired, but make sure to enable `Browser Integration`. Then set up the [KeePassXC-Browser](https://chrome.google.com/webstore/detail/keepassxc-browser/oboonakemofpalcgghocfoadofidjkkk) extension to integrate it with the machine installation of [**KeePassXC**](https://keepassxc.org/).
