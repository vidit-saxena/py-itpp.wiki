py-itpp depends on the ITPP and Boost.Python libraries. Below you will find instructions to install these libraries and then install py-itpp.

# Quick install  
Clone the repo and install the prerequisites:  
> git clone https://github.com/vidits-kth/py-itpp.git  
> cd py-itpp  
> ./install_prerequisites.sh  OR ./install_prerequisites_python3.sh  

If you are installing the Python3 version (recommended), check the notes in install_prerequisites_python3.sh.  

Install py-itpp:  
> make install

Add py-itpp lib to python path:  
> echo export PYTHONPATH=$PYTHONPATH:/<path_to_py-itpp_dir>/lib/gcc >> ~/.bashrc  

Close the shell and open a new one, then validate that everything works fine:  
Open a Python shell and import py-itpp  
> $ python  
> $ > import py_itpp as pyp  

# Step-by-step install
## Prerequisites  
Because installing these libraries can sometimes be confusing, a minimum set of commands that have been tested to work are also provided. Try them without any guarantees.  

### IT++
  
Install  [BLAS](http://www.netlib.org/blas/), [LAPACK](http://www.netlib.org/lapack/) and [FFTW](http://www.fftw.org/) in shared mode  
> $ sudo apt-get install libblas-* liblapack-* libfftw-*  

Download the latest IT++ release tarball: [IT++ download page](https://sourceforge.net/projects/itpp/files/)  
> $ tar -xf itpp-\<version\>.tar.gz  
> $ cd itpp-\<version\>/  
> $ mkdir build  
> $ cd build  
> $ cmake ..  
> $ make  
> $ sudo make install  
  
### Boost.Python
Install Python and Numpy  
> sudo apt-get install python-dev python-numpy  

Download the latest release tarball: [Boost download page](http://www.boost.org/users/download/)  
> $ tar -xf boost_\<version\>.tar.gz  
> $ cd boost_\<version\>/  
> $ ./bootstrap.sh  
> $ sudo ./b2 install --with-python  
  
### Path
By default, both IT++ and Boost.Python are installed in the /usr/local/lib directory. If you choose to install in any other directory, remember to add their location to the PATH environment variable.  
  
Add the libraries to path  
> $ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
  
## py-itpp
Clone the py-itpp repo  
> $ git clone https://github.com/vidits-kth/py-itpp.git  
> $ cd py-itpp  
> $ make install   

py-itpp will get built under lib/gcc/  

Add py-itpp library to python path  
> $ export PYTHONPATH=$PYTHONPATH:/\<path_to_py-itpp_dir\>/lib/gcc  

## Validate  
Open a Python shell and import py-itpp
> $ python
> $ (python shell) > import py_itpp as pyp

You can also try one of the usage examples: https://github.com/vidits-kth/py-itpp/wiki/Usage-Examples  