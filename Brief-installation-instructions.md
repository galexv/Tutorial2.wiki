# Brief installation instructions

For complete overview, see https://github.com/ALPSCore/ALPSCore/wiki/Installation

## Prerequisites

### On Linux

1. Get the following installed:
 * CMake 2.8.12+
 * C++
 * HDF5 1.8+
 * Boost 1.54.0+
 * MPI (e.g., OpenMPI)
 * Git 

### On Mac via `macports`

```bash
$ sudo port selfupdate
$ sudo port install alpscore
$ sudo port uninstall alpscore
```

### On Mac via `homebrew`

#### If you do not have `homebrew` installed, you can try to install it:
```bash
$ xcode-select --install
$ /usr/bin/ruby -e \
"$(curl -fsSL \
https://raw.githubusercontent.com/\
Homebrew/install/master/install)"
```

#### Having it installed, do this:
```bash
$ brew update
$ brew tap homebrew/science
$ brew install alpscore
$ brew uninstall alpscore
```

## Installation of ALPSCore from GitHub (on all systems)

1. If you want to use C++ compiler other than system default (e.g., Intel):
  ```bash
  $ export CC=$(which icc)
  $ export CXX=$(which icpc)
  ```

1. Change directory to where you will be working, clone ALPSCore, build it in some directory:
  ```bash
  $ git clone https://github.com/ALPSCore/ALPSCore.git
  $ cd ALPSCore
  $ export ALPSCore_DIR=$PWD/install
  $ mkdir 000build
  $ cd 000build
  $ cmake -DTesting=OFF -DCMAKE_INSTALL_PREFIX=$ALPSCore_DIR ..
  $ make -j2 install
  $ cd ../.. # you are back in your work directory
  ```
  
## Fetching files for this tutorial

```bash
$ git clone git@github.com:galexv/ALPSCore_Tutorial2.git
$ cd ALPSCore_Tutorial2
$ git checkout shortened
```
**This last line is important!** Otherwise you'll end up with the outdated tutorial.
