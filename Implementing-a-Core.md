To create a new core, you need to implement this API (replace DummyCore with your core name):

```c++
#include "../ir/coreimpl.h"

class DummyCube final: public IR::CubeImpl
{
	// your own private data

public:
	// initialize your cube
	DummyCube(const IR::CubeDef& def): CubeImpl(def), ... {...}

	// insert given data into the cube
	void insert(const IR::Rows&) override;

	// query the cube, and return result
	IR::Cube query(const IR::Query&) override;
};

class DummyCore final: public IR::CoreImpl
{
	// your own private data

public:
	DummyCube* make_cube(const IR::CubeDef& def) override { return new DummyCube(def); }
};

extern "C" DummyCore* init_core() { return new DummyCore(); }
```