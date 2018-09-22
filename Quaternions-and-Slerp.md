Quaternions have been included in this library, mainly because of their Slerp. This makes them very useful in interpolating between rotations.

## Initialization

A quaternion can be initialized like a normal vec4 object:
```
#include "quat.h"

using namespace LinearGL;

quaternion identity = {0.0f, 0.0f, 0.0f, 1.0f};
```

or:
```
quaternion identity = QUATERNION_ID;
```
Furthermore, quaternion objects can also be considered vec4 objects. With all supported operations.

## Rotation

To rotate a 3D vector by a quaternion:

```
vec3 v(0.0f, 1.0f, 0.0f);
quaternion q(0.5f, 0.5f, 0.5f, 0.5f);

vec3 r = Rotate(q, v);
```

To get the quaternion required to rotate from one vector to the other:
```
vec3 v1(0.0f, 1.0f, 0.0f), v2(1.0f, 0.0f, 0.0f);
quaternion q = Rotation(v1, v2);
```

## Slerp
To interpolate between two quaternions, choose a number between 0.0 and 1.0. 0.0 means "completely the first quaternion" and 1.0 means "completely the second quaternion". 0.5 means "halfway in between":

```
quaternion q1(0.5f, 0.5f, 0.5f, 0.5f), q2(1.0f, 0.0f, 0.0f, 0.0f);

quaternion interpolated = Slerp(q1, q2, 0.5f);
```

## Conversion
Quaternions can be converted to Axis Angle rotations and vice versa:
```
vec3 axis(0.0f, 1.0f, 0.0f);
GLfloat angle = PI / 2;

quaternion q = FromAxisAngle(axis, angle);

tie(axis, angle) = ToAxisAngle(q);
```
Note that the rotation around an axis is considered to be in radians.


## Quaternion Matrix
You can also convert a quaternion to a matrix:
```
quaternion q(0.5f, 0.5f, 0.5f, 0.5f);

matrix4 m = MatQuat(q);
```