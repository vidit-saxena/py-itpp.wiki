## Prerequisites:  
Because installing these libraries can sometimes be confusing, a minimum set of commands that have been tested to work are also provided. Try them without any guarantees.  

**IT++** (shared mode):  
http://itpp.sourceforge.net/4.3.1/installation.html  
  
> Install  [BLAS](http://www.netlib.org/blas/), [LAPACK](http://www.netlib.org/lapack/) and [FFTW](http://www.fftw.org/) in shared mode  
> Download the latest IT++ release tarball  
> $ tar -xf itpp-\<version\>.tar.gz  
> $ cd itpp-\<version\>/  
> $ mkdir build  
> $ cd build  
> $ cmake ..  
> $ make  
> $ make install  
  
**Boost.Python**: 
http://www.boost.org/doc/libs/1_66_0/libs/python/doc/html/building/installing_boost_python_on_your_.html  
  
> $ Download the latest release tarball  
> $ tar -xf boost_\<version\>.tar.gz  
> $ cd boost_\<version\>/  
> $ ./bootstrap.sh  
> $ sudo ./b2 install --with-python  
  
By default, both IT++ and Boost.Python are installed in the /usr/local/lib directory. If you choose to install in any other directory, remember to add their location to the PATH environment variable.  
  
Add the libraries to path  
> $ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
  
## Install:  
Clone the py-itpp repo  
> $ git clone https://github.com/vidits-kth/py-itpp.git  
> $ cd py-itpp  
> $ make install  
py-itpp will get built under lib/gcc/  

Add py-itpp library to python path  
> $ export PYTHONPATH=$PYTHONPATH:/\<path_to_py-itpp_dir\>/lib/gcc  

## Validate  
Run one or more examples
> $ python examples/ber_over_awgn_channel.py

You can also try one of the usage examples: https://github.com/vidits-kth/py-itpp/wiki/Usage-Examples