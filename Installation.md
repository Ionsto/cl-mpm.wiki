cl-mpm has a couple of main depenancies.

# SBCL
It requires sbcl with sb-simd enabled

Which can be acquired here: https://www.sbcl.org/

Linux, Windows, and Mac binaries are available

Can be install via package manager:

``sudo apt install sbcl``

In the console we can start a lisp REPL with: ``sbcl --dynamic-space-size 4000``

# Quicklisp
Quicklisp is the de-facto common lisp package manager, which may be found here: https://www.quicklisp.org

At the time of writing installation is done by using curl:
```
curl -O https://beta.quicklisp.org/quicklisp.lisp
sbcl --load quicklisp.lisp
```
And in the sbcl repl typing
```
(quicklisp-quickstart:install)
(ql:add-to-init-file)
```

# Magicl
Magicl is a matrix library that attempts to be flexible and reasonably efficient: https://github.com/quil-lang/magicl.

Speed is gained by leaning heavily on interfacing with BLAS, however I've extend parts of it to use SIMD for performance in the core-loop.

To install the altered version you should clone the forked repo into the quicklisp local-projects folder.

On linux this is:

``~/quicklisp/local-projects/``

on windows it is probably C:/Users/../quicklisp/local-projects

we can then:

``git clone https://github.com/Ionsto/magicl.git``

We can then follow the magicl install steps https://github.com/quil-lang/magicl/blob/master/doc/requirements.md
## Linux
```
apt-get install libffi-dev liblapack-dev libblas-dev libgfortran3
```

## Windows

Although I personally use WSL (and therefore a true Linux setup) to run SBCL on a Windows machine, it is possible to run SBCL natively on Windows.
Magicl currently doesn't work well on Windows due to a bug in a dependency (osicat), and also uses some Linux-specific tooling under the hood.
Additionally, the MPI library cl-mpi may not be well-suited to Windows as it additionally requires an (mpi-enabled) C compiler.

It is possible to run the full stack of SBCL/MAGICL/BLAS through MSYS2 (which solves the compiler/tooling issue), and then use the Windows tool vcpkg to manage the BLAS, LAPACK, and libffi libraries.
It should also be possible to use vcpkg to deal with MPI, although I have not checked this.

# GNUplot
Used for the live plotter

http://www.gnuplot.info/download.html
Note if using wsl & windows, install the Windows gnuplot, then add it to path.
