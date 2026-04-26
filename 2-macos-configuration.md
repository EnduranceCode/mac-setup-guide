# Setup guide for a development machine on macOS

This file contains the **macOS Configuration** section of my [Setup guide for a development machine on macOS](https://github.com/EnduranceCode/mac-setup-guide). The introduction to this guide as well as its full *Table of Contents* can be found on the [README.md](./README.md) file of this repository. The *Table of Contents* of this section is listed below.

## Table of Contents

2. [macOS Configuration](#2-macos-configuration)
    1. [User Accounts and Administrative Access](#21-user-accounts-and-administrative-access)
    2. [Finder and Desktop Defaults](#22-finder-and-desktop-defaults)
    3. [Keyboard and Input](#23-keyboard-and-input)
    4. [Power Management](#24-power-management)
    5. [Custom Folders](#25-custom-folders)
    6. [Shell Configuration](#26-shell-configuration)

## 2. macOS Configuration

### 2.1. User Accounts and Administrative Access

The main principle of this guide is the same as in my Windows setup: avoid doing normal development work with administrative privileges whenever possible.

The computer should have an administrator account available, which should be used only when macOS explicitly requires elevation for:

+ Installing software that writes outside the user home folder
+ Changing system-wide settings
+ Approving privileged helper tools
+ Performing maintenance tasks that are clearly system-level

Daily work such as editing code, running builds, using Git, and working in the shell should happen from the standard user account.

### 2.2. Finder and Desktop Defaults

macOS does not abuse the `Documents` folder in the same way Windows often does, but I still prefer to configure Finder in a way that makes developer work easier.

The following adjustments are recommended:

1. Open **Finder**.
2. Go to `Finder -> Settings`.
3. On the **General** tab, set new Finder windows to open in the home folder or another preferred work location.
4. On the **Sidebar** tab, enable the folders and locations that are actually useful.
5. On the **Advanced** tab, enable `Show all filename extensions`.

Then, enable hidden files in Finder with the keyboard shortcut `Command + Shift + .` whenever needed.

If desired, add `~/code` and `~/workspace` to Finder Favorites for quick access.

### 2.3. Keyboard and Input

The keyboard is one of the areas where I most expect friction on a first Mac laptop, so I want to reduce that friction early.

The following settings are worth checking in `System Settings -> Keyboard`:

+ **Key Repeat**: increase it from the default if typing feels too slow
+ **Delay Until Repeat**: reduce it if desired
+ **Keyboard Shortcuts**: review Spotlight, Mission Control, and Input Source shortcuts to avoid conflicts with development tools
+ **Press Globe key to**: set it only if it is genuinely useful

If external keyboards are used, check modifier key mappings in `System Settings -> Keyboard -> Keyboard Shortcuts -> Modifier Keys`.

Because I am Portuguese but often write in English, and because I use an external US International keyboard, I also want macOS configured so typing in both languages remains practical without changing the general layout too much.

The following approach is recommended:

1. Open `System Settings -> Keyboard -> Input Sources`.
2. Add a **U.S. International** input source, or the closest built-in U.S. international variant available on the installed macOS version.
3. If necessary, keep the plain **U.S.** layout as a secondary option for comparison.
4. Test the resulting layout with the Portuguese characters and accents that are used most often.

The exact macOS label can vary slightly between versions, so the important goal is to keep a U.S.-style layout that still makes Portuguese accents easy to type.

### 2.4. Power Management

Battery health still matters on a laptop that is frequently connected to power. On macOS, review the battery settings in `System Settings -> Battery` and enable the options that help preserve long-term battery health.

Check at least the following settings:

+ **Low Power Mode**: set according to personal preference
+ **Battery Health** or equivalent battery optimization settings
+ Screen turn-off timing when on battery and when connected to power

### 2.5. Custom Folders

For this guide I do not intend to create a `~/dev` folder, as I do on Windows, because Java and Maven will be managed with [SDKMAN!](https://sdkman.io/), which already uses its own folder structure under the home directory.

#### 2.5.1. The `~/code` folder

My preferred folder for Git repositories is `~/code`. Create it with the following command:

```bash
mkdir -p ~/code
```

#### 2.5.2. The `~/workspace` folder

macOS does not appear to clutter the `Documents` folder the way Windows often does, but I still want a dedicated place for work material that is not itself a Git repository. Therefore I will use `~/workspace`.

Create it with the following command:

```bash
mkdir -p ~/workspace
```

### 2.6. Shell Configuration

Modern macOS uses [**zsh**](https://zsh.sourceforge.io/) as the default interactive shell, so this guide uses `~/.zshrc` and `~/.zprofile` instead of Bash-focused startup files.

#### 2.6.1. Verify the default shell

Check the current shell with the following command:

```bash
echo $SHELL
```

The expected output should end with `/zsh`.

#### 2.6.2. Reuse prompt customizations from `system-configuration-files`

The repository [**system-configuration-files**](https://github.com/EnduranceCode/system-configuration-files) already contains a dedicated `zsh` profile under `root/home/user/.zsh_USER`, so that is the setup that should be reused on macOS.

Start by cloning the repository:

```bash
git clone https://github.com/EnduranceCode/system-configuration-files.git ~/code/system-configuration-files
```

Copy the `.zsh_USER` folder from the repository to the home folder:

```bash
cp -r ~/code/system-configuration-files/root/home/user/.zsh_USER ~/
```

Rename the folder and main file so they match the current user name, then fix permissions:

```bash
mv ~/.zsh_USER ~/.zsh_"${USER}"
mv ~/.zsh_"${USER}"/zsh_USER.sh ~/.zsh_"${USER}"/zsh_"${USER}".sh
chmod -R 700 ~/.zsh_"${USER}"
```

Open the `~/.zshrc` file:

```bash
nano ~/.zshrc
```

Add the following snippet to the end of the file:

```bash
# Source the file that enables personal zsh prompt customization and custom aliases
if [ -f ~/.zsh_"${USER}"/zsh_"${USER}".sh ]; then
    . ~/.zsh_"${USER}"/zsh_"${USER}".sh
fi
```

Apply the changes with the following command:

```bash
source ~/.zshrc
```

The provided `zsh` profile already includes prompt customization, `vcs_info` integration for Git branch and dirty state, completion setup, and the generic, Git-related, and developer-related helper files stored in the same folder.
