Welcome to the Astrochem wiki!

This wiki contains information that may be useful to Astrochem users and developers. For a full documentation, see [ReadTheDoc](http://astrochem.readthedocs.org/en/latest/) instead.

# Installation tips

The [INSTALL.md](https://github.com/smaret/astrochem/blob/master/INSTALL.md) file in Astrochem distribution contains generic installation instructions. Here we give some platform-specific installation tips.

## macOS

Astrochem dependencies can be installed with [Homebrew](http://brew.sh) as follows:

```shell
brew install xquartz
brew install gcc6 # warning: this step alone might take ~1h
brew install gcc6 hdf5 plotutils --with-x11
```

During Astrochem configuration, make sure to select the Homebrew versions of GCC and Python

```shell
./configure CC=gcc-6 F77=gfortran-6 PYTHON=python2.7
make
```

## Linux/Ubuntu

The dependencies can be installed with `apt`:

```shell
sudo apt install gfortran libsundials-serial-dev libhdf5-serial-dev libplot-dev plotutils
```

Python modules can be installed with `pip`, as for macOS:

```shell
pip install numpy h5py==2.5.0 cython biggles
```

Compilation is done as follows:

```shell
./configure CPPFLAGS="-I/usr/include/hdf5/serial"
make
```


## Python environement (macOS and Linux)

Astrochem's Python wrapper is compatible with `python 2.4.0` to `2.7.x` only (for now).
Its depencencies may be installed the following way (on Linux as well as macOS, if you installed python with `brew`)

```shell
pip2.7 install numpy h5py==2.5.0 cython biggles
```

### Using virtual envs (Anaconda example)

```shell
conda create --name astrochem python=2.7 cython numpy h5py=2.5.0
```

then activate the environement before you run astrochem/configure

```
conda activate astrochem
```

or, depending exactly how you anaconda distribution is set

```
source activate astrochem
```

biggles can not be installed with conda https://github.com/biggles-plot/biggles

```
conda install pip
pip install biggles
```

## Nix (macos and Linux)

It is possible to install all Astrochem dependencies (including Python modules) using the [`nix`](http://nixos.org/nix). In Astrochem source directory, run:

```shell
nix-shell
./bootstrap
make
```

