Linear GL supports vectors in 2D, 3D and 4D space. These are represented by the C++ objects of type vec2, vec3 and vec4.
In order to use them, you need to include the header "vec.h".

## Initialization
 You can initialize vectors using their constructor:

```
#include "linear-gl/vec.h"

vec3 v3(0.0f, 0.1f, 1.0f);
vec4 v4(v3, 1.0f);
```


Bracket initialization is also possible:
```
vec2 v2 = {1.0f, 0.5f}
```

You can also modify individual coordinates:
```
v3.x = 0.4f;
v3.y = 1.0f;
v3.z = -0.1f;

v4[0] = -1.0f;
v4[1] = 2.5f;
v4[2] = -0.3f;
v4[3] = 2.0f;

v2 = v3.xyz();
```
