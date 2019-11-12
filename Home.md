Welcome to the Astrochem wiki!

This wiki contains information that may be useful to Astrochem users
and developers. For a full documentation, see
[ReadTheDoc](http://astrochem.readthedocs.org/en/latest/) instead.

# Installation tips

The
[INSTALL.md](https://github.com/smaret/astrochem/blob/master/INSTALL.md)
file in Astrochem distribution contains generic installation
instructions. Here we give some platform-specific installation tips.

## macOS

### Using Homebrew

Astrochem dependencies can be installed with [Homebrew](http://brew.sh) as follows:

```shell
brew install xquartz
brew install gcc6 # warning: this step alone might take ~1h
brew install gcc6 hdf5 plotutils --with-x11
```

Once Python has been installed with Homebrew, Python modules can be installed with pip:

```
pip2.7 install numpy h5py==2.5.0
```

During Astrochem configuration, make sure to select the Homebrew
versions of GCC and Python

```shell
./configure CC=gcc-6 F77=gfortran-6 PYTHON=python2.7
make
```

### Using Conda

Alternatively, it is possible to install Astrochem dependencies with
[Conda](http://conda.io). One can create a virtual environment
containing all dependencies (expect for Biggles) with:

```shell
conda create --name astrochem -c conda-forge sundials==2.7.0 python=2.7 cython numpy h5py autoconf automake libtool gfortran_osx-64
```

This environment can be activated with:

```
conda activate astrochem
```

To compile Astrochem, use the following cammands:

```
./bootstrap
./configure CPPFLAGS=-I$CONDA_PREFIX/include LDFLAGS="-Wl,-rpath,$CONDA_PREFIX/lib -L/$CONDA_PREFIX/lib"  --prefix=$CONDA_PREFIX
make
```

Astrochem can be installed in this virtual environment with:

```
make install
```

### Nix

Finally, it is possible to install all Astrochem dependencies
(including Python modules) using [`nix`](http://nixos.org/nix). In
Astrochem source directory, run:

```shell
nix-shell
./bootstrap
make
```

## Linux/Ubuntu

### Using Apt and Pip

On Ubuntu (or Debian) Linux, the dependencies can be installed with
`apt`:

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

### Using Conda

It should be possible to install Astrochem dependencies on Linux using
Conda, but I haven't tested it.

### Using Nix

See the instruction for Nix on macOS.



