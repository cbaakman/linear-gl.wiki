OpenGL uses column major 4x4 matrices to describe transformations of vectors. Linear GL uses this type of matrix also to make it easier to interact with the vertex shaders. However, 4x4 matrices are the only type supported by most functions in Linear GL, but you can use them on vec2, vec3 and vec4 objects.

## Matrix Initialization
In principle, you can manipulate a matrix's individual elements. Like so:
```
# include "linear-gl/matrix.h"

using namespace LinearGL;

matrix4 m;

// Important! The first index is the column, second is row.
m[0][0] = 1.0f;
m[0][1] = 0.0f;
```
However, this is not recommended. Unless you are a mathematical genius and you know what you're doing.
Better is to use the included matrix manipulation functions: MatID, MatTranslate, MatRotAxis, MatScale, MatReflect, MatInverse & MatTranspose.

## Transforming

To transform a vector by a matrix, use the '*' operator:
```
vec3 v(0.0f, 1.0f, 0.0f);
matrix4 m = MatID();

vec3 w = m * v;  // 'w' will be identical to 'v', since this is an identity matrix
```

You can also transform one matrix by another:
```
vec3 v(1.0f, 0.0f, 0.0f), w(0.0f, 1.0f, 0.0f), c;

matrix4 t = MatTranslate(w), r = MatRotAxis(w, PI), m;

m = t * r;  // will first rotate, then translate

c = m * v;  // result will be rotated and translated
```

## Matrix in OpenGL
Since OpenGL and Linear GL both use the same matrix format. You can easily pass a Linear GL matrix on to OpenGL. Simply use the '&' operator:
```
matrix4 matView = MatInverse(MatTranslate(cameraPosition) * MatQuat(cameraOrientation));

glUniformMatrix4fv(modelViewMatrixLocation, 1, GL_FALSE, &matView);
```