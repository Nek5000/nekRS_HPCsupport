## Install

```
module load cuda/13.4.2-iczm gcc/14.3.1 cmake/4.4.3 openmpi/5.0.10_gcc14.3.1
module list

# path to target installed location
export NEKRS_HOME=<your prefered location>/nekrs

CC=gcc CXX=g++ FC=gfortran ./build.sh -DCMAKE_INSTALL_PREFIX=$NEKRS_HOME
```

## Update

**2026-12-08**

Initial version.
