# Setup guide for a development machine on macOS

This file contains the **Development Software and Tools** section of my [Setup guide for a development machine on macOS](https://github.com/EnduranceCode/mac-setup-guide). The introduction to this guide as well as its full *Table of Contents* can be found on the [README.md](./README.md) file of this repository. The *Table of Contents* of this section is listed below.

## Table of Contents

4. [Development Software & Tools](#4-development-software--tools)
    1. [Meld](#41-meld)
    2. [Command Line Fuzzy Finder](#42-command-line-fuzzy-finder)
    3. [Make](#43-make)
    4. [jq](#44-jq)
    5. [ripgrep](#45-ripgrep)
    6. [OpenCode](#46-opencode)
    7. [AWS CLI](#47-aws-cli)
    8. [Granted](#48-granted)
    9. [Docker](#49-docker)
    10. [kubectl](#410-kubectl)
    11. [kubectx](#411-kubectx)
    12. [K9s](#412-k9s)
    13. [Java](#413-java)
    14. [Apache Maven](#414-apache-maven)
    15. [Quarkus CLI](#415-quarkus-cli)
    16. [Node.js](#416-nodejs)
    17. [Terraform](#417-terraform)
    18. [IntelliJ IDEA](#418-intellij-idea)
    19. [Visual Studio Code](#419-visual-studio-code)
    20. [Zed](#420-zed)
    21. [DBeaver](#421-dbeaver)
    22. [Postman](#422-postman)
    23. [Bruno](#423-bruno)

## 4. Development Software & Tools

This guide prefers [Homebrew](https://brew.sh/) for software installation whenever that is practical. For Java and Maven, however, [SDKMAN!](https://sdkman.io/) is preferred because version management matters more than using a single package manager for everything.

### 4.1. Meld

[**Meld**](https://meldmerge.org/) is the visual diff and merge tool, targeted at developers. It allows users to compare two or three files or directories visually, color-coding the different lines.

#### 4.1.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**Meld**](https://meldmerge.org/) with [Homebrew](https://brew.sh/), execute the following command:

```bash
brew install --cask meld
```

### 4.2. Command Line Fuzzy Finder

The [**Command-line Fuzzy Finder | fzf**](https://github.com/junegunn/fzf) is a general-purpose command-line fuzzy finder. It's an interactive filter program for any kind of list; files, command history, processes, hostnames, bookmarks, git commits, etc. It implements a "fuzzy" matching algorithm, so you can quickly type in patterns with omitted characters and still get the results you want.

#### 4.2.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**fzf**](https://github.com/junegunn/fzf), execute the following command:

```bash
brew install fzf
```

To enable shell integration on `zsh`, execute the following command:

```bash
$(brew --prefix)/opt/fzf/install
```

During the installation wizard, enable the options for shell integration, key bindings, and fuzzy completion.

To verify if the installation was properly made, check the output of the following commands:

```bash
fzf --version
fzf --help
```

### 4.3. Make

[**GNU Make**](https://www.gnu.org/software/make/) is a tool which controls the generation of executables and other non-source files of a program from the program's source files.

#### 4.3.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

The BSD `make` command is available on macOS, but I prefer to install GNU Make explicitly to avoid surprises when project scripts expect GNU behavior.

```bash
brew install make
```

On Apple Silicon, GNU Make is typically installed under the Homebrew prefix. To ensure it comes first in the `PATH`, add the following line to `~/.zshrc` if necessary:

```bash
export PATH="$(brew --prefix make)/libexec/gnubin:$PATH"
```

Apply the changes with:

```bash
source ~/.zshrc
```

Verify the installation:

```bash
make --version
```

### 4.4. jq

[**jq**](https://jqlang.org/) is a lightweight and flexible command-line JSON processor.

#### 4.4.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**jq**](https://jqlang.org/), execute the following command:

```bash
brew install jq
```

Verify the installation:

```bash
jq --version
jq --help
```

### 4.5. ripgrep

[**ripgrep**](https://github.com/BurntSushi/ripgrep) is a line-oriented search tool that recursively searches the current directory for a regex pattern.

#### 4.5.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**ripgrep**](https://github.com/BurntSushi/ripgrep), execute the following command:

```bash
brew install ripgrep
```

Verify the installation:

```bash
rg --version
rg --help
```

### 4.6. OpenCode

[**OpenCode**](https://opencode.ai/) is an open source agent that helps you write code in your terminal, IDE, or desktop.

#### 4.6.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**OpenCode**](https://opencode.ai/) using the official install script, execute the following command:

```bash
curl -fsSL https://opencode.ai/install | bash
```

Restart the shell with the following command:

```bash
exec "$SHELL"
```

Verify the installation:

```bash
opencode --version
opencode --help
```

### 4.7. AWS CLI

The [**AWS Command Line Interface (AWS CLI)**](https://aws.amazon.com/cli/) is a unified tool to manage your AWS services. With just one tool to download and configure, you can control multiple AWS services from the command line and automate them through scripts.

#### 4.7.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**AWS CLI**](https://aws.amazon.com/cli/), execute the following command:

```bash
brew install awscli
```

Verify the installation:

```bash
aws --version
```

To install the [AWS Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html), execute the following command:

```bash
brew install --cask session-manager-plugin
```

If the Homebrew cask becomes unavailable in the future, use the installer provided in the [AWS official documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html).

Verify the plugin installation:

```bash
session-manager-plugin
```

### 4.8. Granted

[**Granted**](https://github.com/fwdcloudsec/granted) is a command line interface (CLI) application which simplifies access to cloud roles and allows multiple cloud accounts to be opened in your web browser simultaneously.

#### 4.8.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**Granted**](https://github.com/fwdcloudsec/granted), execute the following command:

```bash
brew install granted
```

Verify the installation:

```bash
granted --version
granted --help
```

To pin [**Granted**](https://github.com/fwdcloudsec/granted) backend to `file`, execute the following commands:

```bash
mkdir -p ~/.granted/keyring
chmod 700 ~/.granted ~/.granted/keyring
granted settings set --setting Keyring.Backend --value file
granted settings set --setting Keyring.FileDir --value "${HOME}/.granted/keyring"
granted settings set --setting ExportSSOToken --value true
```

To list all [**Granted**](https://github.com/fwdcloudsec/granted) settings, execute the following command:

```bash
granted settings list
```

To make `assume` behave correctly in the current `zsh` session, add the following alias to `~/.zshrc`:

```bash
alias assume="source $(brew --prefix)/bin/assume"
```

Apply the shell changes with:

```bash
source ~/.zshrc
```

### 4.9. Docker

[**Docker**](https://www.docker.com/) is an open-source containerization platform. It enables developers to package applications into containers, which are standardized, executable components combining application source code with the operating system libraries and dependencies required to run that code in any environment.

#### 4.9.1. Installation with Rancher Desktop

![macOS](https://img.shields.io/badge/macOS-black)

The [Rancher Desktop documentation](https://docs.rancherdesktop.io/getting-started/installation/#macos) recommends installing from the official DMG rather than from Homebrew. For that reason, the preferred installation path in this guide is:

1. Go to the [Rancher Desktop releases page](https://github.com/rancher-sandbox/rancher-desktop/releases).
2. Download the latest `Rancher.Desktop-<VERSION>.dmg` for Apple Silicon.
3. Open the DMG file.
4. Drag **Rancher Desktop** to the `Applications` folder.
5. Open **Rancher Desktop** from the `Applications` folder.

On first launch, review the configuration and set at least the following:

+ Container engine: `dockerd`
+ Kubernetes: disabled unless it is actually needed
+ Start automatically at login: enabled if desired

Verify the installation with the following commands after Rancher Desktop is running:

```bash
docker info
docker --version
docker compose version
```

### 4.10. kubectl

[**kubectl**](https://kubernetes.io/docs/reference/kubectl/) is the command line tool for controlling Kubernetes clusters. It allows you to deploy applications, inspect and manage cluster resources, and view logs.

#### 4.10.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

If Rancher Desktop is installed, `kubectl` may already be available. Check that first:

```bash
kubectl version --client
```

If `kubectl` is not available or if a standalone installation is preferred, execute:

```bash
brew install kubectl
```

### 4.11. kubectx

[**kubectx**](https://github.com/ahmetb/kubectx/) is a tool to switch between Kubernetes contexts faster.

#### 4.11.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**kubectx**](https://github.com/ahmetb/kubectx/), execute the following command:

```bash
brew install kubectx
```

Verify the installation:

```bash
kubectx --help
kubens --help
```

### 4.12. K9s

[**K9s**](https://github.com/derailed/k9s) provides a terminal UI to interact with your Kubernetes clusters. The aim of the project is to make it easier to navigate, observe and manage your applications in the wild. [**K9s**](https://github.com/derailed/k9s) continually watches Kubernetes for changes and offers subsequent commands to interact with your observed resources.

#### 4.12.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**K9s**](https://github.com/derailed/k9s), execute the following command:

```bash
brew install k9s
```

Verify the installation:

```bash
k9s version
k9s info
```

### 4.13. Java

[**Java**](https://openjdk.org/) is a high-level, class-based, object-oriented programming language that is designed to have as few implementation dependencies as possible. It is a general-purpose programming language intended to let programmers write once, run anywhere, meaning that compiled Java code can run on all platforms that support Java without the need to recompile.

#### 4.13.1. Install SDKMAN!

![macOS](https://img.shields.io/badge/macOS-black)

To install [SDKMAN!](https://sdkman.io/), execute the following command:

```bash
curl -s "https://get.sdkman.io" | bash
```

Open a new terminal or run:

```bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

Verify the installation:

```bash
sdk version
```

#### 4.13.2. Install Java with SDKMAN!

List the available Java versions:

```bash
sdk list java
```

Install a specific Java version by replacing **{IDENTIFIER}** as appropriate:

```bash
sdk install java {IDENTIFIER}
```

Set the default Java version:

```bash
sdk default java {IDENTIFIER}
```

> **Label Definition**
>
> + **{IDENTIFIER}** : Identifier of the desired Java version as shown in the output of the command `sdk list java`

Verify the installation:

```bash
java -version
javac -version
echo $JAVA_HOME
```

### 4.14. Apache Maven

[**Apache Maven**](https://maven.apache.org/) is also managed with [SDKMAN!](https://sdkman.io/) in this guide.

#### 4.14.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

List the available Maven versions:

```bash
sdk list maven
```

Install a specific Maven version by replacing **{IDENTIFIER}** as appropriate:

```bash
sdk install maven {IDENTIFIER}
```

Set the default Maven version:

```bash
sdk default maven {IDENTIFIER}
```

Verify the installation:

```bash
mvn --version
```

### 4.15. Quarkus CLI

The [**Quarkus CLI**](https://quarkus.io/guides/cli-tooling) lets you create Quarkus projects, manage extensions and do essential build and development tasks using the underlying project build tool.

#### 4.15.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**Quarkus CLI**](https://quarkus.io/guides/cli-tooling), execute the following command:

```bash
brew install quarkusio/tap/quarkus
```

Verify the installation:

```bash
quarkus --version
```

### 4.16. Node.js

[**Node.js**](https://nodejs.org/) is a cross-platform, open-source JavaScript runtime environment that runs on the V8 JavaScript engine, and executes JavaScript code outside a web browser.

#### 4.16.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**fnm**](https://github.com/Schniz/fnm), execute the following command:

```bash
brew install fnm
```

Then open the `~/.zshrc` file:

```bash
nano ~/.zshrc
```

Add the following line to the file:

```bash
eval "$(fnm env --use-on-cd --shell zsh)"
```

Apply the shell changes with:

```bash
source ~/.zshrc
```

To install the current LTS version of [**Node.js**](https://nodejs.org/), execute the following command:

```bash
fnm install --lts
fnm default lts-latest
```

Verify the installation:

```bash
fnm --version
node --version
npm --version
```

### 4.17. Terraform

[**Terraform**](https://www.terraform.io/) is an infrastructure as code tool.

#### 4.17.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**tfswitch**](https://tfswitch.warrensbox.com/), execute the following command:

```bash
brew install warrensbox/tap/tfswitch
```

To install or switch to the desired Terraform version, execute:

```bash
tfswitch
```

Verify the installation:

```bash
tfswitch --version
terraform --version
```

### 4.18. IntelliJ IDEA

[**IntelliJ IDEA**](https://www.jetbrains.com/idea/) is an integrated development environment written in Java for developing computer software written in Java, Kotlin, Groovy, and other JVM-based languages. It is developed by JetBrains and is available as an Apache 2 Licensed community edition, and in a proprietary commercial edition.

#### 4.18.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To manage JetBrains tools on macOS, I prefer to use the [**JetBrains Toolbox App**](https://www.jetbrains.com/toolbox-app/), just like I do on Windows.

To install [**JetBrains Toolbox App**](https://www.jetbrains.com/toolbox-app/), execute the following command:

```bash
brew install --cask jetbrains-toolbox
```

After opening **JetBrains Toolbox App**, install the desired edition of [**IntelliJ IDEA**](https://www.jetbrains.com/idea/) from within Toolbox.

#### 4.18.2. Install plugins

##### 4.18.2.1. Install SonarQube plugin

[SonarQube](https://plugins.jetbrains.com/plugin/7973-sonarqube-for-ide) is an IDE extension that helps to detect and fix quality issues as the code is written. To install it, choose `Plugins` from the [**IntelliJ IDEA**](https://www.jetbrains.com/idea/) welcome screen and then, on the `Marketplace` tab search for "SonarQube". Within the listed plugins, click `Install` on the right one and follow the wizard instructions to install it.

##### 4.18.2.2. Install JPA Buddy

[JPA Buddy](https://plugins.jetbrains.com/plugin/15075-jpa-buddy) is an IDE extension that helps developers work efficiently with Hibernate, EclipseLink, Spring Data JPA, Flyway, Liquibase, Lombok, MapStruct, and other related technologies in both Java and Kotlin. To install it, choose `Plugins` from the [**IntelliJ IDEA**](https://www.jetbrains.com/idea/) welcome screen and then, on the `Marketplace` tab search for "JPA Buddy". Within the listed plugins, click `Install` on the right one and follow the wizard instructions to install it.

#### 4.18.3. Set code formatters

##### 4.18.3.1. Java

[Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) seems to be the most popular **Code Style Guide** for [Java](https://www.java.com/en/). This style guide is licensed under the [CC-By 3.0 License](https://creativecommons.org/licenses/by/3.0/) and there's a [repository](https://github.com/google/styleguide) where a formatter configuration file for [**IntelliJ IDEA**](https://www.jetbrains.com/idea/) is available.

To add the above mentioned code style formatter settings, on the [**IntelliJ IDEA**](https://www.jetbrains.com/idea/) welcome screen, choose `All Settings` from the `Customize` tab. Then choose the tab `Editor -> Code Style -> Java`. On this tab, click the `settings` icon choose `Import Scheme/IntelliJ IDEA code style XML` and pick the file(s) with the desired settings.

#### 4.18.4. Configure Version Control

##### 4.18.4.1. Commit

Modern IntelliJ IDEA versions use a **non-modal Commit tool window** (accessible via `Alt + 0` or the checkmark icon on the left sidebar). The **Shelf** tab is contextual; it only appears in the Commit tool window when you have at least one shelved change. To manage your shelf:

1. Open the **Commit** tool window.
2. If you have shelved items, the **Shelf** tab will appear next to the **Changes** tab header.
3. If you do not see the tab, it means your shelf is currently empty.

To move changes to the shelf instead of committing them, take the following steps:

1. In the **Commit** tool window, right-click the files or the `Changes` changelist.
2. Select `Shelf Changes...` from the context menu.
3. Provide a name for the shelf and click `Shelf Changes`. The **Shelf** tab will now become visible.

#### 4.18.5. Configure Build Tools

##### 4.18.5.1. Maven

To customize *Maven*, on the [**IntelliJ IDEA**](https://www.jetbrains.com/idea/) welcome screen, choose `All Settings` from the `Customize` tab. Then choose the tab `Build, Execution, Deployment -> Build Tools -> Maven`. On this tab, change the input boxes listed below as described:

+ **Maven home path** : The path to the chosen [system *Maven* instance](#414-apache-maven)
+ **User setting file** : Check the `Override` checkbox and point to the chosen `settings.xml` file if the project requires one
+ **Local repository** : Check the `Override` checkbox and point to the chosen local repository if the project requires one

This is a per project setting, therefore it might be necessary to set it for every project when opened with [**IntelliJ IDEA**](https://www.jetbrains.com/idea/) for the first time.

#### 4.18.6. Configure Tools

##### 4.18.6.1. Terminal

To customize the *Terminal* in use with [**IntelliJ IDEA**](https://www.jetbrains.com/idea/), on the application welcome screen, choose `All Settings` from the `Customize` tab. Then choose the tab `Tools -> Terminal`. On this tab, change the input boxes listed below as described:

+ **Shell path** : `/bin/zsh`
+ **Default Tab name** : `Terminal`

If you later decide to use another shell through your own configuration, update the `Shell path` accordingly.

This setting will only take effect when starting a new terminal. Therefore, create/add/open a new terminal window and terminate the old one.

This is a per project setting, therefore it might be necessary to set it for every project when opened with [**IntelliJ IDEA**](https://www.jetbrains.com/idea/) for the first time.

#### 4.18.7. Run/Debug Configurations

##### 4.18.7.1. Shorten command line method

To avoid the error `Command line is too long` when running tests it's necessary to set the `Shorten command line` method in the Run/Debug configuration to `JAR manifest`. That can be done for the specific method or class, but it's better to [set it as default](https://stackoverflow.com/a/47927544) on [run/debug configuration templates](https://www.jetbrains.com/help/idea/run-debug-configuration.html#templates).

From the [**IntelliJ IDEA**](https://www.jetbrains.com/idea/) main menu, select `Run -> Edit Configurations...`. On the screen that pops up, click `Edit configuration templates...` (bottom left corner of the pop-up screen). On the following pop-up screen, select the `JUnit` tab.

Then, click on the `Modify options` link (`Alt + M`) and set/select the `Shorten command line` option. Back on the `JUnit` tab, there will be a new dropdown input box named `Shorten command line`. In this new dropdown, choose the `JAR manifest` option. Click the `OK` button once to close the `Select configuration templates` pop-up and again to close the `Run -> Edit Configurations` pop-up. From now on, all the new `JUnit` Run/Debug configurations will use this template.

#### 4.18.8. Configuration

Use **JetBrains Toolbox App** to keep IntelliJ IDEA updated and to manage additional JetBrains tools if needed.

If the `idea` command-line launcher is needed, enable it from IntelliJ IDEA after installation.

### 4.19. Visual Studio Code

[**Visual Studio Code**](https://code.visualstudio.com/), also commonly referred to as **VS Code**, is a source-code editor made by Microsoft with the Electron Framework, for Windows, Linux and macOS. Features include support for debugging, syntax highlighting, intelligent code completion, snippets, code refactoring, and embedded Git.

#### 4.19.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**Visual Studio Code**](https://code.visualstudio.com/), execute the following command:

```bash
brew install --cask visual-studio-code
```

Execute [**Visual Studio Code**](https://code.visualstudio.com) and to enable the [`Settings Sync`](https://code.visualstudio.com/docs/editor/settings-sync) option, click on the gear menu (on the bottom left of the application screen) and select the [`Settings Sync...`](https://code.visualstudio.com/docs/editor/settings-sync) option. When asked to sign in, choose the *GitHub* option and then insert the needed credentials. When asked what preferences to sync, select the checkboxes listed next:

+ Settings
+ Keyboard Shortcuts for each platform
+ User Snippets
+ Extensions
+ UI State

#### 4.19.2. Install extensions

With the [`Settings Sync`](https://code.visualstudio.com/docs/editor/settings-sync) option on, [**Visual Studio Code**](https://code.visualstudio.com) will install all the synced extensions. Wait a while to allow the full synchronization and then check if all of the following extensions were properly installed:

+ [Auto Rename Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag)
+ [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)
+ [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)
+ [Debugger for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-debug)
+ [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
+ [EditorConfig for VS Code](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)
+ [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
+ [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
+ [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)
+ [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat)
+ [Gradle for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-gradle)
+ [IntelliSense for CSS class names in HTML](https://marketplace.visualstudio.com/items?itemName=Zignd.html-css-class-completion)
+ [Language Support for Java(TM) by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.java)
+ [lit-plugin](https://marketplace.visualstudio.com/items?itemName=runem.lit-plugin)
+ [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint)
+ [Maven for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-maven)
+ [Path Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense)
+ [PHP Debug](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug)
+ [PHP Extension Pack](https://marketplace.visualstudio.com/items?itemName=xdebug.php-pack)
+ [PHP Intelephense](https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client)
+ [Prettier - Code Formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
+ [Project Manager for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-dependency)
+ [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance)
+ [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
+ [Python Debugger](https://marketplace.visualstudio.com/items?itemName=ms-python.debugpy)
+ [Rainbow CSV](https://marketplace.visualstudio.com/items?itemName=mechatroner.rainbow-csv)
+ [Smarty](https://marketplace.visualstudio.com/items?itemName=imperez.smarty)
+ [SonarQube for IDE](https://marketplace.visualstudio.com/items?itemName=SonarSource.sonarlint-vscode)
+ [Test Runner for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-test)
+ [XML Tools](https://marketplace.visualstudio.com/items?itemName=DotJoshJohnson.xml)

### 4.20. Zed

[**Zed**](https://zed.dev/) is a high-performance, multiplayer code editor from the creators of [Atom](https://atom-editor.cc/).

#### 4.20.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**Zed**](https://zed.dev/), execute the following command:

```bash
brew install --cask zed
```

### 4.21. DBeaver

[**DBeaver**](https://dbeaver.io/) is a free multi-platform database tool for developers, database administrators, analysts, and all people who need to work with databases.

#### 4.21.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**DBeaver Community**](https://dbeaver.io/), execute the following command:

```bash
brew install --cask dbeaver-community
```

### 4.22. Postman

[**Postman**](https://www.postman.com/) is a popular API client.

#### 4.22.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**Postman**](https://www.postman.com/), execute the following command:

```bash
brew install --cask postman
```

### 4.23. Bruno

[**Bruno**](https://www.usebruno.com/) is an open source API client, aimed to revolutionize the status quo represented by tools like [Postman](https://www.postman.com/), [Insomnia](https://insomnia.rest/) and similar tools out there.

#### 4.23.1. Installation

![macOS](https://img.shields.io/badge/macOS-black)

To install [**Bruno**](https://www.usebruno.com/), execute the following command:

```bash
brew install --cask bruno
```
