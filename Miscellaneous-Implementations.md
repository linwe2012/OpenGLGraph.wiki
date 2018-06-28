# How timer works

```c++
struct glgl_Timer {
	double maxTime;
	double time;
};
std::map<int, glgl_Timer> glgh_timer;
```

1. All timer 's initial `time` will be set to 0, and `maxTime` set to the period
2. Every Loop will traverse all timer and add delta time between 2 frames.
3. If `time` exceeds `maxTime` , time will be set to 0, and timer callback function is called

# Keyboard Message 

1. GLFW, the library I use, has a different system of key board messages. I have to translate them and the dispatch to key callback or char callback



# Camera

1. GL math provide function `glm::lookAt()`. We need to send the position of camera, the viewpoint of camera and the up vector of camera. We will get calculated view matrix.
2. I use yaw, pitch to represent the status of the camera.
3. To move camera manually, I add a function, which allow us to move camera each frame. The velocity of camera is determined by cosine function, which creates an ease in-out transition. Also I provide other transition.

```c++
#define GLGH_SMOOTH_COS 0xB1 //use cosine to soomth the transition
#define GLGH_INSTANT_COS 0xB2 //change camera position instantly
#define GLGH_EASE_IN_COS 0xB3 // use half of cosine function to create ease in transition
#define GLGH_EASE_OUT_COS 0xB4 // use half of cosine function to create ease out transition
#define GLGH_LINEAR 0xB5 //use linear function to do transition
```

```c++
BudgeCamera(float deltaTime, //the delta time between 2 frames
            float time, //the time needed to make the transition.If function is instant, this will be useless.
            int function = GLGH_SMOOTH_COS, //transition function
            float toX=0.0f, float toY=0.0f, float toZ=3.0f, //final XYZ destination
            float toYaw=-90.0f, float toPitch=-0.0f, float toZoom=45.0f, destination
            bool constrainPitch=true //constrain pitch so you won't be like riding a roller coast
           ) 
```