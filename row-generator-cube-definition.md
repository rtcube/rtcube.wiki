### Cube Data Definition

A file containing the definition of data to generate should have the following structure:

* a row starting with ```#``` indicating the beginning of Dimensions' definitions,  
   * followed by rows containing the definitions of Dimensions' columns.

* then another row starting with ```#``` indicating the beginning of Measures' definitions,
   * followed by rows containing the definitions of Measures' columns.

A column-defining row can be of one of the following types:
* ```[min_val,max_val]``` - to generate data ranging from ```min_val``` to ```max_val```  
* ```val1,val2, ...,valn``` - to generate data from the given set of values
* ```fsin [period,amplitude]``` - to generate data according to a sine wave, with the given ```period``` and ```amplitude```. The argument for the sine function (the x-axis) is the row's timestamp.

All the numerical values should be of integer type.

**Note that the first column of each row will be the timestamp Dimension (aside from the columns defined in a user's definition). The timestamp dimension is generated according to the machine's clock in miliseconds.**

### Example:
A sample defitinition file:
```
#Dimensions
2
[2001,2014]
#Measures
1,2,3,1000
fsin [100000,123]
```
A sample row generated from such definition:  
```992992920 2 2005 3 -107```