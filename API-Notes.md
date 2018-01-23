**IT++ Array class**  
itpp::Array is a template class. Therefore, py-itpp contains wrapper to the Array class along with a few pre-defined array types in Array.cpp (double, int, std::complex < double >), and new types may be defined in a similar manner. Note that py-itpp needs to be rebuilt every time a new Array type is added.  

**IT++ Data Structures**  
ITPP vector and matrix data types (Vec<> and Mat<> respectively) can be converted to Numpy ndarrays using the .to_ndrray() method.  

**Wrapping Conventions**  
IT++ method --> py-itpp method  
operator() --> \_\_call\_\_