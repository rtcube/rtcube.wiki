### CUDACORE

CUDACORE is a replaceble module that is responsible for wrapping all cuda-specific code. 

Main API entry point is ```RTCube``` struct. It represents single data cube stored on one GPU. To create ```RTCube``` user have to call ```InitCube``` function with parameters:

* ```cardMemoryPartToFill``` - float value between 0 and 1. It tells how much of currently free memory is filled with cube. For example value of 0.2 means, that 20% of currently free GPU memory will be allocated for cube

* ```dimensionsCount``` - number of cube dimensions

* ```dimensionsSizes``` - array of dimensions sizes

* ```measuresCount``` - number od measures

* ```blocks``` - number of blocks used in all kernels

* ```threads``` - number of threads used in all kernels

For debug purposes both information about cube and its memory can be printed with ```PrintCubeInfo``` and ```PrintCubeMemory``` functions.

To insert any data to cube ```AddPack``` function has to be used with parameters:

* ```cube``` - reference to a cube structure

* ```vecCount``` - number of vectors in currently added pack

* ```d_dims``` - thrust::device_ptr<int> pointing to memory containing dimensions values in dimension after dimension order

* ```d_meas``` - thrust::device_ptr<int> pointing to memory containing measures values in measure after measure oreder

To ask query to a local cube ```ProcessQuery``` function has to be used. Single parameter is struct ```Query```.
