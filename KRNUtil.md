# Overview
This file is the main file that is the core of KirinUtil. This file mainly contains calculation-related functions.

# Methods
## Transform
### Position(SceneObject object, vec3 pos) : `void`
Set the position of `object` to `pos`(World).

### LocalPosition(SceneObject object, vec3 pos) : `void`
Set the position of `object` to `pos` (Local).

### GetPosition(SceneObject object) : `vec3`
Gets the world position of `object`.

### GetLocalPosition(SceneObject object) : `vec3`
Gets the local position of `object`.

### Rotation(SceneObject object, vec3 angle) : `void`
Set the rotation of `object` to `angle`(World).
`angle` is degree.

### LocalRotation(SceneObject object, vec3 angle) : `void`
Set the rotation of `object` to `angle`(Local).
`angle` is degree.

### GetRotation(SceneObject object) : `vec3`
Gets the world rotation of `object`.
The return value is degree.

### GetLocalRotation(SceneObject object) : `vec3`
Obtains the local rotation of the object.
The return value is degree.

### Scale(SceneObject object, vec3 scale) : `void`
Set the size of `object` to `scale`(World).

### LocalScale(SceneObject object, vec3 scale) : `void`
Set the size of `object` to `scale`(Local).

### GetScale(SceneObject object) : `vec3`
Gets the world size of object.

### GetLocalScale(SceneObject object) : `vec3`
Gets the Local size of object.

## Angle conversion
### Deg2Quat(vec3 angle) : `Quaternion`
Convert angle to quaternion.

### Quat2Deg(vec3 angle) : `float`
Convert quaternion to angle.  
**[Note]** The conversion from quaternions to Euler angles may not be unique, and can be inaccurate in certain situations due to an issue called gimbal lock.

### Deg2Rad(vec3/float/int angle) : `float`
Convert angle(Deg) to radian.

### Rad2Deg(vec3/float/int angle) : `float`
Convert radian to angle(Deg)

### RandomRangeInt(int min, int max) : `int`
Returns a random number (int) between `min` and `max`.
[Note] `max` is not included in the random number.

### RandomRangeFloat(int min, int max) : `float`
Returns a random number (float) between `min` and `max`.
[Note] `max` is not included in the random number.

## LookAt
### LookAt(SceneObject targetObj, SceneObject myObj) : `void`
`myObj` faces `targetObj`.

### GetLookAt(SceneObject targetObj, SceneObject myObj) : `vec3`
Returns the angle when `myObj` faces `targetObj` in vec3.

### LookAtVec3(SceneObject myObj, vec3 targetPos) : `void`
Point `myObj` to targetPos.

### GetLookAtVec3(SceneObject myObj, vec3 targetPos) : `vec3`
Returns the angle when `myObj` faces `targetPos` in vec3.


## Distance
### Vec3Distance(vec3 vec3a, vec3 vec3b) : `float`
Returns the distance between `vec3a` and `vec3b`.

### Obj3Distance(SceneObject objA, SceneObject objB) : `float`
Returns the distance between `objA` and `objB`.

### Vec2Distance(vec2 vec2a, vec2 vec2b) : `float`
Returns the distance between `vec2a` and `vec2b`.

### Obj2Distance(SceneObject objA, SceneObject objB) : `float`
Returns the distance (2D (x,y)) between `objA` and `objB`.



## Other
### ExistStr(string orgStr, string searchStr) : `bool`
Returns whether `searchStr` exists in `orgStr`.

### Coroutine(Method action, float time, ...arg) : `void`
A simple coroutine.
- action: specify the function
- time:   Specify time [seconds]
- arg:    Argument [any type is fine]

### Clamp(float value, float min, float max) : `float`
Limits value to the range of `min` (minimum value) and `max` (maximum value).