# Setup guide for a development machine on macOS

## Introduction

My [operating system (OS)](https://en.wikipedia.org/wiki/Operating_system) of choice is [Linux](https://en.wikipedia.org/wiki/Linux), and the distribution that I like to use is [Lubuntu](https://lubuntu.me). Although most of my professional work has been done on [Windows](https://www.microsoft.com/en-us/windows), I now need to use a [macOS](https://www.apple.com/macos/) laptop for professional work, so I created this guide to help me set up that machine in a way that stays close to how I like to work on Windows and Linux while still taking advantage of the native strengths of macOS.

This is my personal guide to set up a development machine on macOS, with a strong focus on Java development on Apple Silicon Macs. The initial content of this repository was taken from the [windows-setup-guide](https://github.com/EnduranceCode/windows-setup-guide) project and is being adapted into a macOS-oriented guide.

This is a very opinionated guide, and I'm still learning how to use macOS, but I've decided to share it because it might be useful to someone and maybe someone out there will be willing to help me improve the methodology presented here. Please feel free to use this guide and make a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) to suggest any improvements that you find important.

## Table of Contents

1. [Fundamental Software](./1-fundamental-software.md)
    1. [Browser](./1-fundamental-software.md#11-browser)
    2. [Terminal](./1-fundamental-software.md#12-terminal)
    3. [Xcode Command Line Tools](./1-fundamental-software.md#13-xcode-command-line-tools)
    4. [Package Manager](./1-fundamental-software.md#14-package-manager)
    5. [Git](./1-fundamental-software.md#15-git)
    6. [KeePassXC](./1-fundamental-software.md#16-keepassxc)
2. [macOS Configuration](./2-macos-configuration.md)
    1. [User Accounts and Administrative Access](./2-macos-configuration.md#21-user-accounts-and-administrative-access)
    2. [Finder and Desktop Defaults](./2-macos-configuration.md#22-finder-and-desktop-defaults)
    3. [Keyboard and Input](./2-macos-configuration.md#23-keyboard-and-input)
    4. [Power Management](./2-macos-configuration.md#24-power-management)
    5. [Custom Folders](./2-macos-configuration.md#25-custom-folders)
    6. [Shell Configuration](./2-macos-configuration.md#26-shell-configuration)
3. [Desktop Software](./3-desktop-software.md)
    1. [GIMP](./3-desktop-software.md#31-gimp)
    2. [Inkscape](./3-desktop-software.md#32-inkscape)
    3. [PDFsam](./3-desktop-software.md#33-pdfsam)
    4. [SpeedCrunch](./3-desktop-software.md#34-speedcrunch)
    5. [Spotify](./3-desktop-software.md#35-spotify)
    6. [VLC](./3-desktop-software.md#36-vlc)
4. [Development Software & Tools](./4-development-software-and-tools.md)
    1. [Meld](./4-development-software-and-tools.md#41-meld)
    2. [Command Line Fuzzy Finder](./4-development-software-and-tools.md#42-command-line-fuzzy-finder)
    3. [Make](./4-development-software-and-tools.md#43-make)
    4. [jq](./4-development-software-and-tools.md#44-jq)
    5. [ripgrep](./4-development-software-and-tools.md#45-ripgrep)
    6. [OpenCode](./4-development-software-and-tools.md#46-opencode)
    7. [AWS CLI](./4-development-software-and-tools.md#47-aws-cli)
    8. [Granted](./4-development-software-and-tools.md#48-granted)
    9. [Docker](./4-development-software-and-tools.md#49-docker)
    10. [kubectl](./4-development-software-and-tools.md#410-kubectl)
    11. [kubectx](./4-development-software-and-tools.md#411-kubectx)
    12. [K9s](./4-development-software-and-tools.md#412-k9s)
    13. [Java](./4-development-software-and-tools.md#413-java)
    14. [Apache Maven](./4-development-software-and-tools.md#414-apache-maven)
    15. [Quarkus CLI](./4-development-software-and-tools.md#415-quarkus-cli)
    16. [Node.js](./4-development-software-and-tools.md#416-nodejs)
    17. [Terraform](./4-development-software-and-tools.md#417-terraform)
    18. [IntelliJ IDEA](./4-development-software-and-tools.md#418-intellij-idea)
    19. [Visual Studio Code](./4-development-software-and-tools.md#419-visual-studio-code)
    20. [Zed](./4-development-software-and-tools.md#420-zed)
    21. [DBeaver](./4-development-software-and-tools.md#421-dbeaver)
    22. [Postman](./4-development-software-and-tools.md#422-postman)
    23. [Bruno](./4-development-software-and-tools.md#423-bruno)
