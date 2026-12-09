# INL / Arco

20 nodes of 8 NVIDIA H200, 64 CPU cores.

## Install

You may need to apply a fix to your nekRS checkout for newer cmake (4.4+):

```
diff --git a/build.sh b/build.sh
index 72824709f..c86de7b64 100755
--- a/build.sh
+++ b/build.sh
@@ -11,7 +11,7 @@ if [ -z ${CC} ] || [ -z ${CXX}  ] || [ -z ${FC}  ]; then
   read -p         "Press ENTER to continue with CC=$CC CXX=$CXX FC=$FC or ctrl-c to cancel"
 fi

-cmd="cmake -S . -B build -Wfatal-errors $@"
+cmd="cmake -S . -B build -DCMAKE_CXX_FLAGS='-Wfatal-errors' $@"
 echo $cmd
 eval $cmd
 if [ $? -eq 0 ] && [ ${NRSCONFIG_NOBUILD} -eq 0 ]; then
```

On a login node:

```
module load cuda/13.4.2-iczm gcc/14.3.1 cmake/4.4.3 openmpi/5.0.10_gcc14.3.1
module list

# path to target installed location
export NEKRS_HOME=<your prefered location>/nekrs

CC=mpicc CXX=mpic++ FC=mpif77 ./build.sh -DCMAKE_INSTALL_PREFIX=$NEKRS_HOME -DENABLE_HYPRE_GPU=OFF
```

## Update

**2026-12-08**

Initial version.
