## Overloaded Functions

```c++
void InitGraphics(int _allowCamera = TRUE, int _anti_aliasing = TRUE);
```

initialize graph

|parameter|explanation|
|------|---|
|`_allowCamera`|allow camera movement when program is started|
|`_anti_aliasing`|anti aliasing using 4 buffers|


```c++
void MovePen(double x, double y, GLfloat z=0.0f);
void DrawLine(double dx, double dy, GLfloat dz = 0.0f);
```

| parameter | explanation |
| --------- | ----------- |
| `x`       | x position  |
| `y`       | y position  |
| `z`       | z position  |


```c++
void SetPenColor(int RGB_Start, float Start_opacity = 1.0f, int RGB_End = -1, float End_opacity=1.0f);
```

| parameter       | explanation                                                  |
| --------------- | ------------------------------------------------------------ |
| `RGB_Start`     | the starting point color, use like 0xffffff to represent colors |
| `Start_opacity` | the alpha channel or the opacity of starting point, maximum(opaque) 1.0f |
| `RGB_End`       | the ending point color, -1 means the same color as starting point |
| `End_opacity`   | the alpha channel or the opacity of starting point, maximum(opaque) 1.0f |



## Featured Functions


### Camera Enable

```c++
void EnableCamera();
```

make camera moves according to mouse position and keyboard hit (WASD)

note:

> camera will take control some mouse controls
>
> cursor will be hidden and constrained to the window
>
> escape key will cancel camera


### Cancel Camera

```c++
void CancelCamera(int Mode= GLGH_BACK);
```

disable camera, which gives back all control to user.

| parameter | explanation                                          |
| --------- | ---------------------------------------------------- |
| `mode`    | the final position the camera will be when it stops. |

| possible input            | explanation                  |
| ------------------------- | ---------------------------- |
| `#define GLGH_BACK 0`     | Move Back to origin position |
| `#define GLGH_FORWARDS 1` | Stay exactly where it is     |


### Move Camera

```c++
void MoveCamera(
	float time,  //time cost to move (seconds)
	int function = GLGH_SMOOTH_COS, //the way it moves ,smooth(cos), linear（GLGH_LINEAR), or instant (GLGH_INSTANT_COS).
	float x = 0.0f, //destination x, please use function ScaleInchesToGLFloat() if you're using inches, then use float to reinforce a trasition from double to GLfloat
	float y = 0.0f, //destination y
	float z = 3.0f, //destination z, note that initial z pos is 3.0f instead of 0.0f
	float yaw = -90.0f, //Euler Angle--yaw
	float pitch = -0.0f, //Euler Angle--pitch
	float zoom = 45.0f, //zoom in or out
	bool constrainPitch = true //constrain pitch form -89.0f to 89.0f
);
```