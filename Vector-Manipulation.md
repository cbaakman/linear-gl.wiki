Linear GL supports vectors in 2D, 3D and 4D space. These are represented by the C++ objects of type vec2, vec3 and vec4.
In order to use them, you need to include the header "vec.h".

## Initialization
 You can initialize vectors using their constructor:

```
#include "linear-gl/vec.h"

using namespace LinearGL;

vec3 v3(0.0f, 0.1f, 1.0f);
vec4 v4(v3, 1.0f);
```


Bracket initialization is also possible:
```
vec2 v2 = {1.0f, 0.5f};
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

As you can see, you can manipulate vec2, vec3 and vec4 as if they were GLfloat arrays of length 2, 3 or 4 respectively.
You can also modify their fields: x,y (or u,v); x,y,z and x,y,z,w.

## Addition and Subtraction

Vectors of the same type can be added and subtracted:

```
vec3 v(0.0f, 0.1f, 2.0f), w(-1.0f, 0.0f, 5.23f), s, a;

a = v + w;  // result will be: -1.0f, 0.1f, 7.23f
s = v - w;  // result will be: 1.0f, 0.1f, -3.23f 
```

## Multiplication and Division

Vectors can be multiplied with and divided by a scalar:

```
vec3 v(0.0f, 1.0f, -1.0f), m, d;

m = 2.0f * v;  // result will be: 0.0f, 2.0f, -2.0f
d = v / 2.0f;  // result will be: 0.0f, 0.5f, -0.5f
```

You can get the vector with reverse direction by taking the negative:

```
vec3 v(0.0f, 1.0f, -1.0f), w;

w = -v;  // result will be: 0.0f, -1.0f, 1.0f
```

## Length and Unit Vectors

Use the Length function to get the length of a vector:
```
vec3 v(1.0f, 2.0f, -2.0f);

GLfloat f = Length(v);  // result will be: 3.0f
```

However, this function calculates a square root value and is computationally expensive.
That's why in some cases, it's more favourable to calculate the squared length (Length2) instead:

```
if (Length2(v) > Length2(w))
  cout << v << " is larger than " << w << endl; 
```

If you divide a vector by it's own length, you get the unit vector of length 1.0 and same direction. There's also a function for that:
```
vec3 v = Unit(w);  // will have length 1.0f
```

You can also use Length to determine the distance between two points in space:
```
vec3 p1(0.0f, 2.0f, 1.0f), p2(1.0f, 0.0f, -1.0f);

GLfloat distance = Length(p1 - p2);  // result will be 3.0f
```

## Dot Product

Calculate the dot product between two vectors of the same type:
```
vec3 v(1.0f, 0.0f, 2.0f), w(-1.0f, 1.0f, 0.0f);

GLfloat d = Dot(v, w);  // result will be -1.0f, 0.0f, 0.0f
```

## Cross Product

You can calculate the cross product between two vec3 vectors or two vec4 vectors:
```
vec3 v(1.0f, 0.0f, 0.0f), w(0.0f, 1.0f, 0.0f);

vec3 c = Cross(v, w);  // result will be parallel to the z-axis
```


## Angle between two Vectors

For this, use the angle function:
```
vec3 v(1.0f, 0.0f, 0.0f), w(0.0f, 1.0f, 0.0f);

GLfloat angle = Angle(v, w);  // result will be half PI
```

Angle results are given in radians, so you can easily use their results in sin and cos functions.
To convert to degrees however, multiply by 180 and divide by PI:
```
GLfloat radians = Angle(v, w);

Glfloat degrees = 180 * radians / PI; 
```

## Projecting one Vector onto another

This can be done using the Project function:
```
vec3 v(1.0f, 1.0f, 0.0f), w(10.0f, 0.0f, 0.0f);

vec3 projection = Project(v, w);
```
The resulting vector will be parallel to the vector that it was projected on, but it's length will be so that it's a projection.

## Vector in OpenGL

You can pass a vector on to a shader program as a uniform variable. Simply use the '&' operator for this:
```
vec3 lightDirection = {0.0f, -1.0f, 0.0f};

glUniform3fv(lightDirectionLocation, 1, &lightDirection);
```