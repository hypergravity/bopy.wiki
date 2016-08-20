Although Python is not that efficient as C/C++ or Fortran, it is very easy-to-use and easy-to-understand and very easy to develop. Lots of Python packages/modules are available for various purposes, making it easy for you to do almost anything you want.

In scientific computing field, as one of the two dominant high-level interpreted languages (MATLAB and Python), Python takes advantages of its open source nature and develops very fast. It is possible to build a program using Python with high performance through various ways, i.e., multi-processing, distributed computing, etc.

## Single core CPU

This is embarrassing and really out of date. Concurrent (time sliced, thus pseodo-parallel) programming is possible, but only if you focus on the start time of all tasks. No real speed up in terms of FLOPS.


## **SMP** (e.g., multi-core computer)

On a **SMP** (systems with multi-processors), the easiest way is to do multi-threading / multi-processing. Unfortunately, due to the GIL in CPython, it is not possible to get any gain on speed using multi-threading (this is a big issue). Therefore, the multi-processing is preferred. But note that the memory is not shared between processes. 

Available packages/modules:
1. threading / _thread
1. multiprocessing
1. parallelpython (pp)

Handy ones:


## distributed (e.g., computer cluster)

Available packages/modules:
1. parallelpython (pp)
1. Celery



- distributed
 - mpi4py
