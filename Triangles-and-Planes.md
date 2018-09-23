Planes and triangles can be useful for calculating in collision detection systems. Planes are also used for clipping in OpenGL.

## Initializing planes

In Linear GL, a plane in 3D space is represented by its plane equation, a, b, c, d:

```
#include "linear-gl/plane.h"

using namespace LinearGL;

// This creates a plane through 0.0f, 1.0f, 0.0f pointing up along the y-axis.
plane3 plane = {0.0f, 1.0f, 0.0f, -1.0f};

```

If you have a normal vector, you can use this as well to initialize the plane:

```
vec3 normal = {0.0f, 1.0f, 0.0f};
plane3 plane(normal, -0.5f);
```

You can also make LinearGL calculate a plane from a triangle. That is, three vectors describing the points:
```
vec3 triangle[] = {
  {-1.0f, 0.0f, 0.0f},
  {0.0f, 0.0f, 1.0f},
  {1.0f, 0.0f, 0.0f}
};

plane3 plane(triangle);
```

## Plane distance
To calculate the distance between a point 'p' and a plane:
```
plane3 plane = ...
vec3 p = ...

GLfloat distance = Distance(p, plane);
```

## Plane projection
To calculate the projection 'r' of point 'p' onto a plane (derived from a triangle):
```
vec3 triangle[] = {
  {-1.0f, 0.0f, 0.0f},
  {0.0f, 0.0f, 1.0f},
  {1.0f, 0.0f, 0.0f}
};

plane3 plane(triangle);
vec3 p = {0.0f, 1.0f, 0.0f};

vec3 r = Projection(p, plane);  // result will be: 0.0f, 0.0f, 0.0f
```

And to check whether 'r' is actually inside the triangle:
```
if (PointInsideTriangle(triangle, r))
  cout << r << " is inside the triangle" << endl;
```

## Reflection Matrix

To reflect a series of points in a plane, you can create a matrix:
```
#include "matrix.h"

vec3 triangle[] = {
  {-1.0f, 0.0f, 0.0f},
  {0.0f, 0.0f, 1.0f},
  {1.0f, 0.0f, 0.0f}
};

plane3 plane(triangle);
vec3 p = {0.0f, 1.0f, 0.0f};

matrix4 reflect = MatReflect(plane);

vec3 r = reflect * p;  // result will be: 0.0f, -1.0f, 0.0f
```

## Planes in OpenGL

To pass on a plane equation to an OpenGL shader program. Use the '&' operator:
```
plane3 clippingPlane = {0.0f, 1.0f, 0.0f, -0.5f};

glUniform4fv(clippingPlaneLocation, 1, &clippingPlane);
```