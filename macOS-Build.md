# macOS Build

Here is a log of the installation trial I did on a MacBook Air 2020 running macOS Big Sur.

This laptop had previously not been used for any programming whatsoever, so all requirements should be listed here to get this running.

It has an Intel Iris Plus Graphics card with 1536 MB Memory with 1,1 GHz Dual-Core Intel Core i3 CPU.

## Prerequisites

First, we need git, g++, etc.

### Install xcode commandline tools

    sudo xcode-select --install

Note: This took forever to install.

### Install Homebrew

Install from [here](https://brew.sh/). Optionally, update your existing version:

    brew update
    brew upgrade

Note: Trying to install just git via brew failed somehow, as it told me I needed git first. Either installing homebrew again, updating or simply installing xcode commandline tools resolved this issue.

### Install Dependencies

    brew install glew
    brew install sdl2
    brew install sdl2_image
    brew install sdl2_mixer
    brew install sdl2_ttf
    brew install glm
    brew install boost

### Cloning, Compiling, Building Examples

Clone the repo:

    cd ~
    git clone https://github.com/weigert/TinyEngine

Execute TinyEngine Installation:

    cd TinyEngine
    sudo make all

Attempt a build of the examples:

    cd examples/0_Empty
    make all

