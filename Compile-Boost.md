## Download Boost
You can choose version of Boost to download in its [website](https://boostorg.jfrog.io/artifactory/main/release/).

## Set compiling Parameters
For example, you can choose GCC toolchain and python3 to compile Boost.
```bash
./bootstrap.sh --prefix=$HOME/.local/boost --with-toolset=gcc --with-python=/usr/bin/python3
```
The installation directory of boost is set to be `~/.local/boost`, which means the header directory is `~/.local/boost/include` and the link directory is `~/.local/boost/lib`. If you want uninstall Boost, you can simply remove the directory `~/.local/boost`.

## Add MPI
If you want to compile the Boost.mpi library, you need to do some modifying in the setting file `project-config.jam`.
- If you use OpenMPI of MPICH, you need to add the following into the file `project-config.jam`:
```jam
using mpi ;
```
- If you use Intel MPI, you need to add:
```jam
using mpi : mpicxx ;
```

## Compile and Install
```bash
./b2 --target=shared,static
./b2 install --prefix=$HOME/.local/boost --buildtype=complete
```