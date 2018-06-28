Welcome to the OpenGLGraph wiki!

# Overview

This is a library that supports most of functions in "Graphics.h" used in ZJU for teaching.

It uses OpenGL to render all graphic component. Therefore, it inevitably disagrees with "Graphic.h" which use Win API to draw.

### Differences

1. "Graphic.h" use Win API, which only store all the pixels. OpenGL, however has to store all vertices. Hence, to erase something, "Graphic.h" will set pixels to background color, while OpenGL will delete 2 vertices.  This means OpenGL will be a little hard to separate a line(a feature that will be added). 
2. It is deprecated to clear the screen and to re-draw, since OpenGL has stored all vertices in memory. 

# All Wikis
- [How to Compile](https://github.com/linwe2012/CProject/wiki/How-To-Compile)

- [Dynamic Object](https://github.com/linwe2012/OpenGLGraph/wiki/Dynamic-Object)
  - [Vertex Buffer Object](https://github.com/linwe2012/OpenGLGraph/wiki/Dynamic-Object#vbos)
  - [Vertex Array Object](https://github.com/linwe2012/OpenGLGraph/wiki/Dynamic-Object#ebos)
  - [Recycle](https://github.com/linwe2012/OpenGLGraph/wiki/Dynamic-Object#recycle-system)

- [Feature Function Intro](https://github.com/linwe2012/OpenGLGraph/wiki/Feature-Function-Intro)
  - [Overloaded Functions](https://github.com/linwe2012/OpenGLGraph/wiki/Feature-Function-Intro#overloaded-functions)
  - [Featured Functions](https://github.com/linwe2012/OpenGLGraph/wiki/Feature-Function-Intro#featured-functions)
