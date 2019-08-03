```
Pyn                                                                                      Python 3D Game Engine and Renderer
```
***

# Documentation
#### Contents
* [Introduction](#intro)
   * [Getting Started](#start)
* [Init](#init)
* [Mouse](#mouse)
* [Window](#window)
* [Camera](#camera)
* [Meshes](#objects)
   * [Objects](#objects)
   * [Meshes](#cubes)
   * [Polygons](#polygons)
   * [Custom Meshes](#customs)
***

<a name = "intro"></a>
## Introduction to Pyn
Pyn is a Python 3D game engine and renderer. It is great for creating your own 3D games from scratch with Python, and includes great mesh tools and environmental features. Pyn allows simple physics and easy manipulation to create 3D visualizers, games, and more. Pyn has lighting, materials, and textures, and is completely free and open-source. It is very easy to use and create your own meshes and renders, as well as built-in mesh tools to manipulate your meshes.

<a name = "start"></a>
## Getting Started
Starting with Pyn is very simple:
```Python
from Pyn3D import *
```
All Pyn programs must begin with the `init()` script.

The `Camera` class creates a camera in your scene.

The `Mouse` class creates a mouse, and allows editing of the cursor and other properties.

The `window()` function creates and updates the window with your specifications.

Simple example program:
```Python
from Pyn3D import *

init()
# initialize window
cam = Camera(pos = (0, 0, -5))
mouse = Mouse()
# creates a camera and mouse object

Light(pos = (0, 3, 0), strength = 10)
Cube(pos = (0, 0, 0))
# creates a light and cube object

while True:
    window(cam)
    # updates the window
```

<a name = "camera"></a>
## Camera
Cameras are needed in Pyn programs for visualization.
```Python
Camera(pos, rot, fly, fixed, spd)
```
###### Position:
 * Vector3 tuple
 * The position of the camera
```Python
Camera(pos = (0, 0, -5))
```
###### Rotation:
 * Vector2 tuple
 * The rotation of the camera
```Python
Camera(rot = (0, 0))
```
###### Flight:
 * Bool
 * If the camera can fly using Q and E keys
```Python
Camera(fly = False)
```
###### Fixed:
 * Bool
 * If the camera cannot move using W, A, S, and D keys
```Python
Camera(fixed = False)
```
###### Speed:
 * Float
 * Speed of the camera when moving
```Python
Camera(spd = 0.5)
```
###### Bounding Box:
 * List of Vector3 tuples
 * Bounding box vertices for collision detection
```Python
cam.bbox = [(-0.5, -0.5, -0.5), (0.5, -0.5, -0.5), (0.5, 0.5, -0.5), (-0.5, 0.5, -0.5), (-0.5, -0.5, 0.5), (0.5, -0.5, 0.5), (0.5, 0.5, 0.5), (-0.5, 0.5, 0.5)]
```
###### Check Collisions:
 * Object
 * Checks collisions with other object
```Python
cam.checkCollisions(cube)
```

<a name = "objects"></a>
## Objects
Objects are empty 3D objects which can be used for displaying visuals.
```Python
Object(pos, size, material, parent, physic)
```
###### Position:
 * Vector3 tuple
 * The position of the objects
```Python
Objects(pos = (0, 0, -5))
```