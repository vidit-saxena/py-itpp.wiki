py-itpp depends on the ITPP and Boost.Python libraries. Below you will find instructions to install these libraries and then install py-itpp.

## Installation
Clone this repo.  

### Python3:  
```
cd py-itpp  
./install_prerequisites_python3.sh  
make install  
pip3 install -e .  
```
Close the terminal and open a new one.   

### Python2:  
```
cd py-itpp  
./install_prerequisites.sh  
```
Open src/makefile and replace  
```
libboost_python3 -> libboost_python  
libboost_numpy3 -> libboost_numpy  
INCLUDE_PATH := $(INCLUDE_PATH) -I/usr/include/python2.7  
```
Install this package:  
```
make install  
pip install -e .  
```
Close the terminal and open a new one.  

## Usage
```python
import py_itpp as pyp
a = pyp.vec('0:10:100')
print(a)  
```
You can also try one of the usage examples: https://github.com/vidits-kth/py-itpp/wiki/Usage-Examples  