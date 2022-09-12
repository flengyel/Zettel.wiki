These are skeletal notes for compiling SageMath 9.6 under Ubuntu Linux 20.04. My installation of Ubuntu Linux runs under WSL2, which has its own configuration. I use MobaXTerm to launch Ubuntu, but I digress.

1. Create a directory ```$HOME/sage```.
2. Untar the source into ```$HOME/sage```.
2. Create the following file ```$HOME/sagenv.sh``` to set environment variables and create configure scripts.

```bash
# Source these variables
export PATH=$HOME/sage/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:
export SAGE_HOME=$HOME/sage/sage-9.6
export SAGE_LOCAL=$HOME/sage/local
export MAKE="make -j4"

./configure --prefix=$SAGE_LOCAL --with-system-givaro=no --enable-d3js \
            --enable-gap3 --enable-gap_jupyter --enable-gap_jupyter \
            --enable-gap_jupyter --enable-gap_jupyter --enable-pari_galpol \
            --enable-pari_jupyter --enable-pysingular --enable-python_igraph \
            --enable-r_jupyter --enable-singular_jupyter --enable-lidia \
            --enable-p_group_cohomology --enable-coxeter3 --enable-lie
```