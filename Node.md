Node is the basic unit of a rtcube cluster. It loads a selected core and listens on a UDP port - for data to insert - and on a TCP port - for CubeSQL queries. It parses all received data/queries, passes it thru toIR() functions, and feeds into the Core. In case of queries - after it's done, it sends its result.

### Usage
```sh
LD_LIBRARY_PATH=./lib ./bin/gpunode core_type(dummy/cuda) cubedef_file tcp_host:port udp_host:port
```

* **core_type** - type of the core, used as a part of the name of library to load - librt**core_type**core.so. rtcube contains two built-in cores: dummy (and useless) and cuda.
* **cubedef_file** - name of a file in CubeSQL cubedef format, which defines the database schema.
* **tcp_host:port** - endpoint to listen for CubeSQL select queries
* **udp_host:port** - endpoint to listen for incoming UDP data packages for insertion

Both IPv4 and IPv6 are supported - for IPv6 use "[ip-here]:port" format.