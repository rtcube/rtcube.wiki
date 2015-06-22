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

To ask query to a local cube ```ProcessQuery``` function has to be used. Single parameter is struct ```RTQuery```. Example below shows how to build ```RTQuery``` struct. In complete system, ```RTQuery``` struct is builded from IR structs automatically.

`
//Query struct init
	//Parameters:
	//dimensionsCount - number of dimensions in vectors
	//measuresCount - number of measures in vectors
	//operationsCount - number of operations to perform (ex. SUM(m0))
	Querry q = InitQuerry(dimensionsCount, measuresCount, operationsCount);

	//Sample Query is:
	//SELECT d0 d3 SUM(m0) CNT(m2) SUM(m2) FROM CUBE
	//WHERE d0 IN <0 19>
	//AND d1 IN{ 0 1 3 }
	//AND d2 IN{ 0 2 4 }

	//Mark with 1 vector dimensions to select (from example: d0 i d3)
	q.d_SelectDims[0] = 1;
	q.d_SelectDims[3] = 1;

	//Prepare where clauses limits
	q.d_WhereDimMode[0] = RTCUBE_WHERE_RANGE;	//d0 from range
	q.d_WhereDimMode[1] = RTCUBE_WHERE_SET;		//d1 from set
	q.d_WhereDimMode[2] = RTCUBE_WHERE_SET;		//d2 from set
	q.d_WhereDimMode[3] = RTCUBE_WHERE_MAXRANGE;	//d3 is selected so, if there is no other where limit,
                                                        //MAXRANGE value has to be setted here

	//Number of possible values for dimensions
	q.d_WhereDimValuesCounts[0] = 20;	//number of values in range
	q.d_WhereDimValuesCounts[1] = 3;	//number of values in set
	q.d_WhereDimValuesCounts[2] = 3;	//number of values in set
	q.d_WhereDimValuesCounts[3] = dimRanges[3];	//number of all values for dimension

	//Set starts and ends of ranges
	q.d_WhereStartRange[0] = 0;
	q.d_WhereStartRange[3] = 0;

	q.d_WhereEndRange[0] = 19;
	q.d_WhereEndRange[3] = dimRanges[3];

	//Here we specifie all values of sets
	q.d_WhereDimVals = thrust::device_malloc<int>(6);
	q.d_WhereDimVals[0] = 0;
	q.d_WhereDimVals[1] = 1;
	q.d_WhereDimVals[2] = 3;
	q.d_WhereDimVals[3] = 0;
	q.d_WhereDimVals[4] = 2;
	q.d_WhereDimVals[5] = 4;

	//And here we specifie where are values in array above for each dimension taken from set
	q.d_WhereDimValsStart[1] = 0;
	q.d_WhereDimValsStart[2] = 3;

	//Operations on measures are described here. First array tells on which measure operation is undertaken
        //Second array tells which operation
	q.OperationsMeasures[0] = 0;
	q.OperationsMeasures[1] = 2;
	q.OperationsMeasures[2] = 2;

	//Tutaj jakie to mają być operacje
	q.OperationsTypes[0] = RTCUBE_OP_SUM;
	q.OperationsTypes[1] = RTCUBE_OP_CNT;
	q.OperationsTypes[2] = RTCUBE_OP_SUM;

	PrintQuerry(q);
`

Result of ```RTQuery``` is ```QueryResult``` struct. It contains rows of data for every possible combination of selected dimensions. It can be printed with ```PrintQueryResult``` function. 

All described objects have to be destroyed with proper ```Free*``` functions.