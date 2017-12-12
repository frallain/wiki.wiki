
https://stackoverflow.com/questions/1942298/wrapping-a-c-library-in-python-c-cython-or-ctypes/1942472#1942472

http://docs.python-guide.org/en/latest/scenarios/clibs/

Micha Gorelick, Ian Ozsvald-High Performance Python_ Practical Performant Programming for Humans-O'Reilly Media (2014)


## writing C extension module
https://docs.python.org/3.5/extending/extending.html

## ctypes (foreign function interface)
- C and C++
- extra overhead versus Cython or SWIG
- ctypes is in the python standard library, swig and boost are not. Swig and boost rely on extension modules and are therefore tied to python minor versions which indepentent shared objects are not. building a swig or boost wrappers can be a pain, ctypes makes no build requirements
- ctypes has the advantage that you don't need to satisfy any compile time dependency on python, and your binding will work on any python that has ctypes, not just the one it was compiled against.


https://mail.python.org/pipermail/python-list/2009-July/544321.html
http://tungwaiyip.info/blog/2009/07/16/ctype_performance_benchmark
My overall observation is that ctypes function has an overhead that is
2 to 3 times to a similar C extension function. This may become a
limiting factor if the function calls are fine grained. Using ctypes
for performance enhancement is a lot more productive if the interface
can be made to medium or coarse grained.

https://news.ycombinator.com/item?id=7230820
http://www.jiaaro.com/python-performance-the-easyish-way
http://www.maxburstein.com/blog/speeding-up-your-python-code/
https://stackoverflow.com/a/1942472

https://stackoverflow.com/questions/145270/calling-c-c-from-python
If you’re trying to use it with C++, be sure to evade name mangling via extern "C".


## Cython (ex Pyrex)

This is the most commonly used tool for compiling to C, covering both
numpy and normal Python code (requires some knowledge of C)

http://cython.org/
http://cython.readthedocs.io/en/latest/src/tutorial/clibraries.html
- C and C++
- superset of Python that allows for the calling of C functions as well as declaring types on variables to increase performance
- great at wrapping numpy

http://www.maxburstein.com/blog/speeding-up-your-python-code/
https://www.ibm.com/developerworks/community/blogs/jfp/entry/Python_Meets_Julia_Micro_Performance?lang=en

https://stackoverflow.com/a/5686873

https://stackoverflow.com/questions/145270/calling-c-c-from-python
I recommend using the runcython command line utility, it makes the process of using Cython extremely easy. If you need to pass structured data to C++, take a look at Google's protobuf library, it's very convenient.


## cffi (C foreign function interface), a new alternative for ctypes
http://cffi.readthedocs.io/en/latest/installation.html
- only C (not C++) ?

It brings a fresh look for FFI:
    it handles the problem in a fascinating, clean way (as opposed to ctypes)
    it doesn't require to write non Python code (as in SWIG, Cython, ...)

https://gist.github.com/tonyseek/7821993

## Boost.Python
- C++ only (?)
http://www.boost.org/doc/libs/1_49_0/libs/python/doc/
The Boost Python Library is a framework for interfacing Python and C++. It allows you to quickly and seamlessly expose C++ classes functions and objects to Python, and vice-versa, using no special tools -- just your C++ compiler. It is designed to wrap C++ interfaces non-intrusively, so that you should not have to change the C++ code at all in order to wrap it, making Boost.Python ideal for exposing 3rd-party libraries to Python. The library's use of advanced metaprogramming techniques simplifies its syntax for users, so that wrapping code takes on the look of a kind of declarative interface definition language (IDL).


- https://stackoverflow.com/questions/1942298/wrapping-a-c-library-in-python-c-cython-or-ctypes/1942472#1942472

- https://stackoverflow.com/questions/145270/calling-c-c-from-python
Boost.Python is one of the more user-friendly libraries in Boost, for a simple function call API it is quite straightforward and provides boilerplate you'd have to write yourself. It's a bit more complicated if you want to expose an object-oriented API.

## SWIG
http://www.swig.org/
- C and C++
- https://stackoverflow.com/questions/145270/calling-c-c-from-python

##  pybiond11
https://pybind11.readthedocs.io/en/latest/
- C++11 only

• Shed Skin—An automatic Python-to-C converter for non- numpy code
• Numba—A new compiler specialized for numpy code
• Pythran—A new compiler for both numpy and non- numpy code
• PyPy—A stable just-in-time compiler for non- numpy code that is a replacement for
the normal Python executable

## Pypy

## Numba
http://numba.pydata.org/
It works "by generating optimized machine code using the LLVM compiler infrastructure at import time, runtime, or statically (using the included pycc tool)".

