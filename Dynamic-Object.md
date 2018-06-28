A dynamic object is an array that store vertices of shapes, whose vertices might range from 1 to `sizof(GLuint)`.  All it's members are listed below.

```c++
template <class T> 
class DynamicObject
{
public:
	DynamicObject(bool(*_compare)(const T &base, const T &toBeTested));
	~DynamicObject();
	void begin(T _EBO_info, int _ifSmoothColor);
	void end();
	void add(Vertex vtx);
	void remove(const T &_EBO_info);
	void clear();

	std::vector<T>EBO_info;
	std::vector<GLuint>EBO_indices;
	std::vector<GLuint>EBO_recycle;
	std::vector<GLuint>EBO;

	std::vector<Vertex>VBO;
	GLuint VBO_max_id;

	glm::vec3 beginColor;
	glm::vec3 endColor;

	GLuint Strides;
    //the function used to compare whether shape are the same.
	bool(*compare)(const T &base,const T &toBeTested);

	int ifSmoothColor;
};
```

## VBOs

Vertex Buffer Object(VBO) stores all vertices of all shapes in an array.

`VBO_max_id` is the max size of VBO, It serves EBO illustrated below.

## EBOs

Element Buffer Object stores the indices to VBO. A VBO contains shapes of different number of vertices, Therefore it is essential to inform OpenGL which vertices in VBO will construct a shape,  and which will construct another. `VBO_max_id` will be useful when adding vertices cuz it is the index of vertex we are about to add to VBO.

```c++
std::vector<T>EBO_info;
std::vector<GLuint>EBO_indices;
std::vector<GLuint>EBO_recycle;
std::vector<GLuint>EBO;
```

1. `EBO_info` the information needed to identify a shape.
2. `EBO_indices` number of indices(vertices) of a single shape

## Recycle System

Since trying to erase certain number of vertices is too costly, we don't want to reallocate memory each time a vertex is removed. What we can do, however, is to recycle the positions of vertices deleted. Therefore EBO_recycle stores all the indices of that is deleted. All we need to do is to delete the indices(EBO), and put them in recycle. If we want to draw new elements, we have to first check if recycle bin is empty. If not, we will assign recycled indices to the new vertex. Use max id as index if other wise.