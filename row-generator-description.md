### Row Generator
This program is used for generating data for the _RTCube_ system.

##### Short description
When run, the user inputs the number of data blocks (each containing ```1000000``` rows of data) he wishes to generate. The generator will generate the data, and send it to the systems' _gpunodes_.

##### Reading configuration
To read the configuration files - with _gpunodes's_ addresses, and the data definition,  the 
```LoadAddressesFile``` and ```LoadCubeFile``` functions from ```Generator.h``` are used.

```
std::vector<socket_info*> LoadAddressesFile(std::string filename)
cube_info* LoadCubeFile(std::string filename)
```

##### Generation
After inputting the number of data blocks to generate, the program will start ```n``` (defaults to 2) threads, each to generate the desired number of data blocks.  
This is done by invoking the ```StartGenerating``` function of the ```Generator``` namespace, providing the number of blocks to generate, pointers to ```cube_info``` and a vector of pointers to ```socket_info``` structs, and the number of threads.

```void StartGenerating(int no_blocks, cube_info *cube, std::vector<socket_info*> sockets, int no_threads)```

##### Sending
Each row is generated as a vector containing ```proto::value``` values (see ```proto/proto.h```). It is then serialized to a string using the ```proto::serialize``` function. Each column will be preceeded with a value indicating its' length in bytes.

The serialized rows' strings are then concatenated to one packet, to fit the socket buffer (set to ```4096```). The packets are then sent over UDP to the _gpunodes_, using the Round-Robin schema.