# Welcome to the Astrochem wiki!

This wiki contains information that may be useful to Astrochem users and developers. For a full documentation, see [ReadTheDoc](http://astrochem.readthedocs.org/en/latest/) instead.

## Installation tips

The [INSTALL.md](https://github.com/smaret/astrochem/blob/master/INSTALL.md) file in Astrochem distribution contains generic installation instructions. Here we give some platform-specific installation tips.

### MacOS X

Astrochem dependencies can be installed with MacPorts as follows:

```shell
sudo port install gcc49 sundials hdf5 python27 py27-numpy py27-biggles py27-h5py
```

Make sure to select the MacPorts versions of GCC and Python during Astrochem configuration:

```shell
% ./configure CC=gcc-mp-4.9 FC=gfortran-mp-4.9  F77=gfortran-mp-4.9  CPPFLAGS="-I/opt/local/include" LDFLAGS="-L/opt/local/lib"
% make
```




