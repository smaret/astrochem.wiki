Welcome to the Astrochem wiki!

This wiki contains information that may be useful to Astrochem users and developers. For a full documentation, see [ReadTheDoc](http://astrochem.readthedocs.org/en/latest/) instead.

# Installation tips

The [INSTALL.md](https://github.com/smaret/astrochem/blob/master/INSTALL.md) file in Astrochem distribution contains generic installation instructions. Here we give some platform-specific installation tips.

## macOS

Astrochem dependencies can be installed with [Homebrew](http://brew.sh) as follows:

```shell
brew tap homebrew/science
brew install gcc6 sundials hdf5 python plotutils --with-x11
```

Once Python has been installed with Homebrew, Python modules can be installed with `pip`:

```shell
pip2.7 install numpy h5py==2.5.0 cython biggles
```

Make sure to select the Homebrew versions of GCC and Python during Astrochem configuration:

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
./configure CPPFLAGS="-I/usr/lib/include/hdf5/serial"
make
```



