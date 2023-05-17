# User guide

## 0 – [Intro](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/Intro)

* [What is UnitTestBot C/C++](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/Intro#what-is-unittestbot-cc)
* [Why to install both server and client](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/Intro#why-to-install-both-server-and-client)
* [Make sure you can build your project](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/Intro#make-sure-you-can-build-your-project)
* [Check the supported language features](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/Intro#check-the-supported-language-features)

## 1 – [Check system requirements](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/system-requirements)

## 2 – [Install the UnitTestBot server](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install-server)

* [For **Linux** or **macOS**](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/linux-macos)
   * [Set up Docker](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/set-up-docker-os)
   * [Install dependencies and GCC](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install-dependencies-gcc9)
   * [Install server](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install-server-on-ubuntu)
* [For **Windows**](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/windows)
   * Using WSL
      * [Set up WSL](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install-wsl)
      * [Install dependencies and GCC](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install-dependencies-gcc9)
      * [Install server](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install-server-on-ubuntu)
   * Using Docker via WSL
      * [Set up WSL](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install-wsl)
      * [Set up Docker](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/set-up-docker-os)
      * [Install dependencies and GCC](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install-dependencies-gcc9)
      * [Install server](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install-server-on-ubuntu)

## 3 – [Install the UnitTestBot client](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install_client)

### 3a – [Visual Studio Code plugin](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/vscode-overall)

* [Install and configure the plugin](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/vscode-install-and-configure)
* [Generate tests with default configuration](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/vscode-generate-tests)
* [Fine-tune test generation](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/vscode-fine-tune)
* [Get use of test results](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/vscode-get-use-of-results)

### 3b – [CLion plugin](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/clion-overall)

* [Install and configure the plugin](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/clion-install-and-configure)
* [Generate tests with default configuration](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/clion-generate-tests)
* [Fine-tune test generation](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/clion-fine-tune)
* [Get use of test results](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/clion-get-use-of-results)

### 3c – [GitHub Action](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/GitHub-action)

## Supported syntax

* [C](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/c-syntax)
* [C++](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/cpp-syntax)

# Contributor guides

## Developer guides

* To do
* Create a release
* Testing release in Docker
* Label usage guideline
* Troubleshooting

## Advanced

* How UTBot works
* How types are fetched and stored
* Makefiles
* Symbolic Stdin
* Lazy initialization
* Symcretes
* Objects of symbolic size
* UTBot Logging Principles
* Targets
* Compile database
* Coverage
* Generating and running tests
* Incrementality
* Linking bitcode
* Preparing sources for KLEE
* Stubs inside
* KLEE patches
