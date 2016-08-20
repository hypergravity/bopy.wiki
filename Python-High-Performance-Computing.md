Although Python is not that efficient as C/C++ or Fortran, it is very easy-to-use and easy-to-understand and very easy to develop. Lots of Python packages/modules are available for various purposes, making it easy for you to do almost anything you want.

In scientific computing field, as one of the two dominant high-level interpreted languages (MATLAB and Python), Python takes advantages of its open source nature and develops very fast. It is possible to build a program using Python with high performance through various ways

If **SMP** (systems with multi-processors), the easiest way is to do multi-threading / multi-processing. Unfortunately, due to the GIL in CPython, it is not possible to get any gain on speed using multi-threading.
Therefore, the multi-processing is preferred.

- distributed
 - mpi4py
