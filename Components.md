[[system-graph.png]]

## cubesql - CubeSQL structures and parser

### tokenizer.h

##### auto CubeSQL::tokenize(string data) -> vector&lt;token>
Splits given string into a vector of tokens.

### parser.h

##### auto CubeSQL::parse(string data) -> CubeSQL::Select
##### auto CubeSQL::parse(vector&lt;token> data) -> CubeSQL::Select
Parses given string / vector of tokens, and returns a Select query structure.

##### auto CubeSQL::parseCubeDef(vector&lt;token> data) -> CubeSQL::CubeDef
##### auto CubeSQL::parseCubeDef(string data) -> CubeSQL::CubeDef
Parses given string / vector of tokens, and returns a CubeDef structure.

### cubedef.h

##### struct CubeSQL::CubeDef
Definition of CubeSQL cube.

### query.h

##### struct CubeSQL::Select
Parsed CubeSQL query.

## proto - LPString (Length-Prefixed String) protocol implementation
It encodes a list of values by serializing each value to [X: 1 byte - value length][V: X bytes - value], and concatenating such units.

Probably will get renamed to "lpstring" in future.

### proto.h

##### struct value
A value, which might be a string, an int, or a float. You're expected to know what it is from an other source (eg. code of your application, that created it). If you don't, look at your CubeSQL::CubeDef.

##### auto read(istream& in) -> std::optional&lt;value>;
Reads a single value from the given stream.

##### auto unserialize(string) -> vector&lt;value>;
##### auto unserialize&lt;T...>(string) -> tuple&lt;T...>;
Splits given string into values and returns them. Can automatically convert it to provided types if you pass them as template arguments.

##### auto write(ostream& out, value) -> void;
Write a single value to the given stream.

##### auto serialize(vector&lt;value>) -> string;
##### auto serialize(vector&lt;string>) -> string;
##### auto serialize(T...) -> string;
Join given values into a string.

## ir - Intermediate Representation

### IR.h
This module contains data structures used internally by the system. They're created by passing CubeSQL structures thru toIR functions and/or returned from Core's methods. They're passed to Core's methods or to librtquery, as a result of Core's query.

They're much simpler than CubeSQL ones, as things like arrays and sets of strings are transformed to simple, int-based fields by toIR.

##### struct IR::CubeDef
Simplified version of CubeSQL::CubeDef.

##### struct IR::Rows
Simplified version of data to insert.

##### struct IR::Query
Simplified version of CubeSQL::Select.

##### struct IR::Cube
Simple CPU-based cube, used as Core::query() return value.

### core.h
An API for interacting with a Core.

#### class IR::Core

##### Core(string type)
Load Core (plugin) of a given type.

##### auto make_db(IR::CubeDef) -> IR::DB
Create new, empty database, with given definition.

#### class IR::DB

##### auto def() -> const IR::CubeDef&
Return the definition of this database.

##### void insert(IR::Rows)
Insert given rows to this database.

##### auto query(IR::Query) -> IR::Cube
Execute given query and return its results.

### coreimpl.h
Used to implement new cores, see [[Implementing a Core]].

## to_ir - Functions for converting hi-level structures into IR.

### to_ir.h

##### auto toIR(CubeSQL::CubeDef) -> IR::CubeDef
Converts given CubeSQL:CubeDef into IR::CubeDef.

##### auto toIR(CubeSQL::CubeDef, IR::CubeDef, vector&lt;vector&lt;proto::value>>) -> IR::Rows
Converts given vector of rows into IR::Rows. Requires both CubeSQL::CubeDef and IR::CubeDef to perform the conversion.

##### auto toIR(CubeSQL::CubeDef, IR::CubeDef, CubeSQL::Select) -> IR::Query
Converts given CubeSQL::Select into IR::Query. Requires both CubeSQL::CubeDef and IR::CubeDef to perform the conversion.

## dummycore, cudacore - Cores
They:
1. implement the API specified in ir/coreimpl.h (by extending IR::CoreImpl and IR::CubeImpl classes);
2. define extern "C" CORENAMECore* init_core() function which returns new instance of a IR::CoreImpl-inheriting class;
3. are linked into a librtCORENAMEcore.so, which is later loaded by IR::Core.

Their files shall never be used directly by other components.

## gpunode - Database [[Node]] (executable)
This is THE rtcube executable. It loads a selected core, and listens on a UDP port - for data to insert - and on a TCP port - for CubeSQL queries. It parses all received data/queries, passes it thru toIR() functions, and feeds into the Core. In case of queries - after it's done, it sends its result.

## librtquery
This is a library for querying the rtcube. It sends given queries to the given nodes, and then merges their results. It has two APIs - a C++ one (query.hpp) and a C one (query.h) - the second one is provided so it's easy to use librtquery thru ffi in interpreted languages.

### query.hpp

##### auto RTCube::connect(vector&lt;string> hostports) -> vector<fd>
Opens TCP sockets to given hostports, and returns a vector of file descriptors.

* File descriptors are stored in fd objects (implicitly convertible to int), that automatically close them when they get destroyed, so you don't need to close them yourself.

##### auto RTCube::query(vector&lt;int> sockets, string cubedef, string cubesql) -> IR::Cube
##### auto RTCube::query(const vector&lt;fd>& sockets, string cubedef, string cubesql) -> IR::Cube
1. Parse and interpret given cubesql query (with the help of cubedef)
2. Send it thru the given sockets.
3. Wait for all the results.
4. Merge and return the results.

##### auto RTCube::query(vector&lt;string> hostports, string cubedef, string cubesql) -> IR::Cube
connect() to given hostports, and then query() them.

## rtquery.py
Python bindings to librtquery, based on cffi.

### import rtquery

##### rtquery.connect(addresses)
Opens TCP sockets to given addresses. Addresses is a list of socket.create_connection-compatible tuples.

##### rtquery.query(sockets[/addresses], cubedef, cubesql)
Run the query (using RTCube::query) and return its result.

* If addresses are passed, sockets = connect(addresses) - and they get automatically closed at the end of query().