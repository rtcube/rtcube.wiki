### Syntax for running the program:
    ./row-generator addresses_filename cube_filename [no_threads]

Parameters:  
* _addresses_filename_ - the path to the file containing addresses of gpunodes to send data to (see [Configuration](row generator configuration) )
* _cube_filename_ - the path to the file containing the definition of data to generate (see [Configuration](row generator configuration) )
* _no_threads_ - the number of threads used by the generator for generating data. The more the threads, the more       data will be generated per block (see [Usage](row generator usage) ). **This parameter is optional** (by default the number of threads used equals to 2).