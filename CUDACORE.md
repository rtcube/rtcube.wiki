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
//Inicjalizacja struktury Query
	//Parametry:
	//dimensionsCount - liczba wszystkich wymiarów w wektorze
	//measuresCount - liczba wszystkich miar w wektorze
	//operationsCount - liczba operacji jakie chcemy wykonać na miarach w query (np. select d0 d3 sum(m0) sum(m1) max(m1) from ...
	//to są 3 operacje na miarach m0 i m1
	Querry q = InitQuerry(dimensionsCount, measuresCount, operationsCount);

	//Inicjalizujemy takie Query:
	//SELECT d0 d3 SUM(m0) CNT(m2) SUM(m2) FROM CUBE
	//WHERE d0 IN <0 19>
	//AND d1 IN{ 0 1 3 }
	//AND d2 IN{ 0 2 4 }

	//Oznaczamy 1 te wymiary wektora, które chcemy selectować (czyli z przykładu d0 i d3)
	q.d_SelectDims[0] = 1;
	q.d_SelectDims[3] = 1;

	//Tutaj pokazujemy jakie mają być limity w where
	q.d_WhereDimMode[0] = RTCUBE_WHERE_RANGE;	//d0 będzie brane z zakresu
	q.d_WhereDimMode[1] = RTCUBE_WHERE_SET;		//d1 będzie brane ze zbioru
	q.d_WhereDimMode[2] = RTCUBE_WHERE_SET;		//d2 będzie brane ze zbioru
	q.d_WhereDimMode[3] = RTCUBE_WHERE_MAXRANGE;	//d3 jest selectowane więc jeśli nie ma dla niego nic w where,
	//to trzeba ustawić _MAXRANGE

	//Tutaj dla każdego z wymiarów, dla którego mamy jakieś ograniczenie wpisujemy ile jest możliwych wartości
	q.d_WhereDimValuesCounts[0] = 20;	//ile wartości w zakresie
	q.d_WhereDimValuesCounts[1] = 3;	//ile wartości w ziorze
	q.d_WhereDimValuesCounts[2] = 3;	//ile wartości w zbiorze
	q.d_WhereDimValuesCounts[3] = dimRanges[3];	//ile wszystkich wartości dla wymiaru

	//Tutaj wpisujemy początki i końce zakresów
	q.d_WhereStartRange[0] = 0;
	q.d_WhereStartRange[3] = 0;

	q.d_WhereEndRange[0] = 19;
	q.d_WhereEndRange[3] = dimRanges[3];

	//Tutaj kolejno wpisujemy wszystkie zbiory wartości z where
	q.d_WhereDimVals = thrust::device_malloc<int>(6);
	q.d_WhereDimVals[0] = 0;
	q.d_WhereDimVals[1] = 1;
	q.d_WhereDimVals[2] = 3;
	q.d_WhereDimVals[3] = 0;
	q.d_WhereDimVals[4] = 2;
	q.d_WhereDimVals[5] = 4;

	//I teraz tutaj wpisujemy dla tych wymiarów, które mają wartości ze zbiorów, na którym indeksie w tablicy wyżej
	//zaczyna się zbiór dla danego wymiaru
	q.d_WhereDimValsStart[1] = 0;
	q.d_WhereDimValsStart[2] = 3;

	//Tutaj wpisujemy dla jakich miar chcemy wykonywać operacje
	q.OperationsMeasures[0] = 0;
	q.OperationsMeasures[1] = 2;
	q.OperationsMeasures[2] = 2;

	//Tutaj jakie to mają być operacje
	q.OperationsTypes[0] = RTCUBE_OP_SUM;
	q.OperationsTypes[1] = RTCUBE_OP_CNT;
	q.OperationsTypes[2] = RTCUBE_OP_SUM;

	PrintQuerry(q);
`